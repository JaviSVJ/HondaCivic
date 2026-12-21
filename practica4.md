---
layout: default
title: "Práctica 4 - FollowLine IoT"
permalink: /practica4/
---

# Práctica 4 - FollowLine IoT

**Asignatura:** Sistemas Empotrados en Tiempo Real  
**Grado:** Ingeniería de Robótica Software  
**Universidad:** Universidad Rey Juan Carlos  
**Equipo:** HondaCivic  
**ID de equipo:** 11

---

## 1. Introducción y objetivos

En esta cuarta práctica hemos trabajado con un coche autónomo cuyo objetivo es completar un circuito siguiendo una línea negra en el menor tiempo posible, evitando perderla y deteniéndose correctamente ante el obstáculo situado al final.

Desde el principio decidimos utilizar FreeRTOS para separar el control del robot y las comunicaciones en tareas con distintas prioridades. Para la conducción hemos implementado un PID y un comportamiento de recuperación si ninguno de los tres sensores infrarrojos detecta la línea. Durante el recorrido, el robot también informa de los distintos eventos mediante MQTT.

Nuestro objetivo era encontrar un equilibrio entre velocidad y estabilidad sin que el envío de mensajes interfiera en la conducción. Después de ajustar los parámetros sobre el coche real, hemos conseguido completar el circuito en aproximadamente 8,6-8,9 segundos.

---

## 2. Materiales y componentes utilizados

Para el desarrollo de la práctica hemos utilizado los componentes que incorpora el propio coche.

| Componente | Función |
| --- | --- |
| Arduino UNO | Control de los sensores, motores y comportamiento del robot. |
| ESP32-CAM | Conexión WiFi y comunicación con el servidor MQTT. |
| Tres sensores infrarrojos ITR20001 | Detección de la posición de la línea. |
| Sensor de ultrasonidos | Detección del obstáculo situado al final del circuito. |
| Cuatro motores DC | Desplazamiento y giro del coche. |
| Controladora de motores | Control de velocidad y sentido de giro de los motores. |
| LED RGB | Indicación visual de si el coche está detectando la línea. |
| Batería | Alimentación de los componentes del robot. |

En cuanto al software, hemos utilizado Arduino IDE para programar ambas placas y las siguientes librerías:

- Arduino_FreeRTOS.
- FastLED.
- WiFi.
- Adafruit MQTT.
- Adafruit MQTT Client.

También hemos utilizado Mosquitto para comprobar los mensajes publicados en el servidor MQTT y un simulador desarrollado como herramienta de apoyo para probar el comportamiento sigue líneas.

---

## 3. Arquitectura general del sistema

Hemos repartido el trabajo entre las dos placas del coche:

- **Arduino UNO:** lectura de sensores, control de motores y LED, PID y generación de mensajes.
- **ESP32-CAM:** conexión WiFi, mantenimiento de MQTT y publicación de los mensajes recibidos por UART.

```text
 Sensores infrarrojos        Sensor de ultrasonidos
           |                          |
           +------------+-------------+
                        |
                  Arduino UNO
                    FreeRTOS
                        |
           +------------+-------------+
           |                          |
      Control PID                Mensajes JSON
           |                          |
        Motores                      UART
                                      |
                                   ESP32
                                      |
                                     WiFi
                                      |
                                Servidor MQTT
```

Así, el Arduino se centra en el comportamiento del robot y el ESP32 gestiona las operaciones de red. Conectarse al servidor o recuperar una conexión perdida no se ejecuta dentro del controlador de los motores.

---

## 4. Implementación mediante FreeRTOS

Desde el comienzo de la práctica decidimos trabajar directamente con FreeRTOS.

En lugar de reunir todas las funcionalidades dentro de la función `loop()` de Arduino, hemos dividido el programa en tres tareas, cada una encargada de una parte concreta del funcionamiento del robot.

Las tareas que hemos creado son las siguientes:

| Tarea | Prioridad | Periodicidad o espera | Pila solicitada |
| --- | ---: | --- | ---: |
| taskUltrasonido | 4 | Espera nominal de 50 ms entre mediciones | 128 |
| taskControl | 3 | Un tick de FreeRTOS | 200 |
| taskSerial | 1 | Un tick durante la vuelta | 192 |

Cuanto mayor es el número de prioridad, mayor es la prioridad de ejecución de la tarea.

La creación de las tareas se realiza dentro de la función `setup()`:

```cpp
BaseType_t ok = pdPASS;

if (xTaskCreate(taskControl, "Control",
                200, NULL, 3, NULL) != pdPASS)
    ok = pdFAIL;

if (xTaskCreate(taskUltrasonido, "Ultra",
                128, NULL, 4, NULL) != pdPASS)
    ok = pdFAIL;

if (xTaskCreate(taskSerial, "Serial",
                192, NULL, 1, NULL) != pdPASS)
    ok = pdFAIL;
```

También comprobamos que todas las tareas se han creado correctamente, ya que el Arduino UNO dispone de una cantidad bastante limitada de memoria RAM.

En caso de que alguna tarea no pueda crearse, deshabilitamos los motores y mostramos un mensaje de error:

```cpp
if (ok != pdPASS) {
    offMotor();
    Serial.println(F("Error creando tareas (falta RAM)"));
    for (;;);
}
```

De esta forma evitamos que el coche pueda comenzar a funcionar si alguna de las tareas necesarias no está disponible.

La función `loop()` queda completamente vacía, puesto que el funcionamiento del robot se encuentra repartido entre las tres tareas.

### 4.1. Tarea de ultrasonidos

La tarea `taskUltrasonido` es la encargada de realizar las mediciones de distancia utilizando el sensor de ultrasonidos.

Le hemos asignado la prioridad más alta, con valor 4, debido a la importancia que tiene detectar el obstáculo final y detener el robot a tiempo.

Si el coche no detectase correctamente el obstáculo o la información de distancia llegase demasiado tarde, podría terminar chocando contra él.

Esta tarea realiza una medición, almacena la distancia obtenida en una variable compartida y después cede el procesador mediante:

```cpp
vTaskDelay(pdMS_TO_TICKS(50));
```

La espera solicitada es de 50 milisegundos. El intervalo real entre mediciones depende también del tiempo empleado en medir y de la resolución de los ticks de FreeRTOS.

Aunque la tarea tenga la prioridad más alta, no está ejecutándose continuamente, ya que permanece bloqueada durante parte del tiempo y permite que las demás tareas se ejecuten.

### 4.2. Tarea de control

La tarea `taskControl` es la parte principal del comportamiento sigue líneas.

Se encarga de:

- Leer los tres sensores infrarrojos.
- Determinar si el robot está detectando la línea.
- Actualizar el LED RGB.
- Consultar la distancia al obstáculo.
- Ejecutar el controlador PID.
- Establecer las velocidades de los motores.
- Detectar la pérdida y recuperación de la línea.
- Actualizar las estadísticas de seguimiento.

Le hemos asignado una prioridad de 3, superior a la tarea encargada de las comunicaciones.

Para conseguir una ejecución lo más periódica posible utilizamos:

```cpp
TickType_t ultimoDespertar = xTaskGetTickCount();

while (true) {
    // Lectura de sensores y control del coche
    vTaskDelayUntil(&ultimoDespertar, 1);
}
```

En nuestro Arduino, un tick de FreeRTOS corresponde aproximadamente a 15-16 milisegundos, aunque depende de la configuración utilizada.

Hemos utilizado `vTaskDelayUntil()` en lugar de `vTaskDelay()` para la tarea de control porque nos interesa mantener una periodicidad lo más constante posible.

Con `vTaskDelay()`, el tiempo de ejecución de las instrucciones se añadiría a la espera de cada iteración. En cambio, `vTaskDelayUntil()` utiliza como referencia el instante de activación anterior.

Esto resulta especialmente útil al trabajar con un controlador PID, ya que las variaciones en el intervalo entre lecturas pueden afectar a su comportamiento.

### 4.3. Tarea de comunicación serie

La tarea `taskSerial` se encarga de generar y enviar todos los mensajes que posteriormente serán publicados mediante MQTT.

Entre sus funciones están:

- Esperar la confirmación de conexión del ESP32.
- Enviar el mensaje de inicio de vuelta.
- Enviar los mensajes PING.
- Gestionar los eventos de pérdida y recuperación de línea.
- Enviar la detección del obstáculo.
- Enviar el tiempo final de la vuelta.
- Enviar las estadísticas de línea visible.

Esta tarea tiene la prioridad más baja, con valor 1.

Hemos tomado esta decisión porque consideramos más importante mantener el coche dentro del circuito que enviar un mensaje en un instante exacto.

Si la tarea de control o la de ultrasonidos necesitan ejecutarse, pueden hacerlo antes que la tarea de comunicaciones.

Durante la vuelta, la tarea de comunicación consulta los eventos pendientes y los temporizadores, y después cede el procesador mediante `vTaskDelay(1)`.

---

## 5. Comunicación y sincronización entre tareas

La tarea de ultrasonidos escribe la variable compartida `distance`, mientras que la de control consulta su valor para decidir si el coche debe detenerse. Como un `float` ocupa varios bytes en el Arduino UNO, otra tarea podría leerlo mientras se está actualizando y obtener un valor parcialmente modificado.

Para evitarlo hemos utilizado secciones críticas tanto en la escritura como en la lectura:

```cpp
// Tarea de ultrasonidos
taskENTER_CRITICAL();
distance = d;
taskEXIT_CRITICAL();

// Tarea de control
taskENTER_CRITICAL();
float d = distance;
taskEXIT_CRITICAL();
```

También utilizamos este mecanismo para proteger la cola de eventos y copiar las estadísticas al finalizar la vuelta.

Intentamos que las secciones críticas sean cortas, dejando fuera operaciones más costosas como el envío por el puerto serie.

---

## 6. Estados de funcionamiento del robot

Para organizar las fases del recorrido definimos una máquina de estados:

```cpp
enum Estado {
    ESPERANDO,
    CORRIENDO,
    PARADO
};
```

| Estado | Comportamiento |
| --- | --- |
| ESPERANDO | Los motores permanecen detenidos hasta recibir la confirmación de conexión del ESP32. |
| CORRIENDO | Se ejecuta el PID, se generan los PING y se registran eventos y estadísticas. |
| PARADO | Al detectar el obstáculo dentro de la distancia de parada, se establece el PWM de ambos lados a cero y se envían los mensajes finales. |

```text
            Inicio del programa
                     |
                     v
                 ESPERANDO
                     |
          Confirmación del ESP32
                     |
                     v
                 CORRIENDO
                     |
           Detección del obstáculo
                     |
                     v
                  PARADO
```

Esta máquina de estados evita que el coche vuelva a moverse después de finalizar el recorrido.

---

## 7. Seguimiento de línea mediante sensores infrarrojos

El coche dispone de tres sensores infrarrojos en su parte inferior, conectados a los siguientes pines:

```cpp
#define PIN_ITR20001_LEFT   A2
#define PIN_ITR20001_MIDDLE A1
#define PIN_ITR20001_RIGHT  A0
```

En cada ejecución de la tarea de control realizamos las tres lecturas:

```cpp
int l = analogRead(PIN_ITR20001_LEFT);
int m = analogRead(PIN_ITR20001_MIDDLE);
int r = analogRead(PIN_ITR20001_RIGHT);

bool hayLinea = (l >= UMBRAL ||
                 m >= UMBRAL ||
                 r >= UMBRAL);
```

Las lecturas pueden tomar valores de 0 a 1023.

Hemos establecido un umbral de 900 y consideramos que hay línea si al menos uno de los sensores alcanza dicho valor.

```cpp
int UMBRAL = 900;
```

Esto simplifica el cálculo del error del PID al clasificar la posición en un conjunto reducido de situaciones.

Aunque la lectura es analógica, para el control utilizamos una posición discreta. Una mejora sería aprovechar directamente la intensidad de las tres lecturas para estimar la posición de forma continua.

---

## 8. Controlador PID

Una de las partes a las que más tiempo hemos dedicado durante la práctica ha sido al ajuste del comportamiento sigue líneas.

Para esta parte hemos utilizado un controlador PID discreto que modifica la velocidad de los motores izquierdo y derecho en función de la posición de la línea.

El objetivo es conseguir que el coche se mantenga lo más centrado posible, tanto en las rectas como en las curvas, sin reducir demasiado la velocidad.

### 8.1. Cálculo del error

Para determinar el error hemos asignado diferentes valores según los sensores que detectan la línea.

| Izquierdo | Central | Derecho | Error |
| --- | --- | --- | ---: |
| Sí | No | No | -2 |
| Sí | Sí | No | -1 |
| No | Sí | No | 0 |
| No | Sí | Sí | 1 |
| No | No | Sí | 2 |

Cuando solamente detecta la línea el sensor central, consideramos que el coche está correctamente situado y el error es cero.

Si la línea se encuentra hacia la izquierda, el error toma un valor negativo y, si se encuentra hacia la derecha, toma un valor positivo.

Cuanto más alejada se encuentra la línea del sensor central, mayor es el valor absoluto del error.

Cuando ninguno de los tres sensores detecta la línea, dejamos de aplicar el cálculo habitual del PID y ejecutamos el comportamiento de recuperación de línea.

Si los tres sensores detectan la línea simultáneamente, el código toma un error igual a cero. La combinación en la que únicamente detectan los dos sensores exteriores no tiene un error asignado expresamente y conserva el valor anterior.

### 8.2. Componentes del PID

El controlador PID está formado por tres componentes: proporcional, integral y derivativa.

La corrección se calcula mediante:

```text
Corrección = Kp × error
           + Ki × integral
           + Kd × derivada
```

Los valores que hemos utilizado finalmente son:

```cpp
float Kp = 30;
float Ki = 0.6;
float Kd = 155;
```

#### Componente proporcional (Kp)

Se encarga de generar una corrección en función del error actual.

Cuanto más alejado se encuentre el coche del centro de la línea, mayor será la corrección que se aplicará a los motores.

Un valor demasiado elevado de Kp puede hacer que el coche corrija de manera demasiado brusca y comience a oscilar de un lado a otro.

Por otro lado, un valor demasiado bajo puede provocar que el coche no sea capaz de reaccionar suficientemente rápido al llegar a una curva.

#### Componente integral (Ki)

Tiene en cuenta los errores acumulados a lo largo del tiempo.

Su función es ayudar a corregir pequeñas desviaciones persistentes que no desaparecen solamente con la componente proporcional.

La calculamos mediante:

```cpp
integral += error;
integral = constrain(integral, -100, 100);
```

Hemos limitado el valor de la integral entre -100 y 100 para evitar que crezca indefinidamente y genere correcciones excesivas.

En nuestra implementación la componente integral tiene un peso bastante reducido en comparación con las otras dos, ya que nos interesa principalmente conseguir una respuesta rápida a los cambios de dirección del circuito.

#### Componente derivativa (Kd)

La componente derivativa tiene en cuenta cómo cambia el error entre dos lecturas consecutivas.

```cpp
float derivada = error - errorAnterior;
```

Nos ayuda a reaccionar ante cambios rápidos en la posición de la línea y a reducir parte de las oscilaciones que aparecen durante el seguimiento.

Ha sido una componente importante durante el ajuste de nuestro coche, especialmente en las transiciones entre rectas y curvas.

Finalmente calculamos la corrección completa:

```cpp
float correccion = Kp * error +
                   Ki * integral +
                   Kd * derivada;

errorAnterior = error;
```

Nuestro PID no introduce explícitamente el intervalo de muestreo en el cálculo de la integral y la derivada. Los parámetros se han ajustado directamente para la periodicidad utilizada en la tarea de control.

Por tanto, si modificásemos significativamente dicha periodicidad, tendríamos que volver a comprobar y posiblemente reajustar los valores del controlador.

### 8.3. Aplicación del PID a los motores

Una vez obtenida la corrección, calculamos las velocidades de ambos lados del coche.

```cpp
velocidadBase = VEL_RECTA;

int velocidadIzquierda =
    constrain(velocidadBase + correccion,
              0, velocidadMax);

int velocidadDerecha =
    constrain(velocidadBase - correccion,
              0, velocidadMax);
```

La velocidad base utilizada es:

```cpp
int VEL_RECTA = 200;
```

Y el valor máximo de PWM está limitado a 255.

Cuando el error y la corrección son aproximadamente cero, ambos lados del coche avanzan a una velocidad similar.

Cuando el coche detecta que la línea se encuentra hacia la izquierda, reduce la velocidad de los motores izquierdos y aumenta la de los derechos, provocando un giro hacia la izquierda.

Si la línea se encuentra hacia la derecha, ocurre lo contrario.

Por último, aplicamos las velocidades calculadas:

```cpp
setMotors(velocidadIzquierda, velocidadDerecha);
```

Utilizamos `constrain()` para asegurarnos de que los valores enviados a los motores nunca salen del rango permitido de 0 a 255.

### 8.4. Ajuste de los parámetros del PID

Durante las pruebas nos encontramos con configuraciones que funcionaban en rectas, pero provocaban oscilaciones al entrar en las curvas.

Realizamos numerosos ajustes de Kp, Ki y Kd hasta encontrar una combinación que permitiera circular a buena velocidad, reaccionar ante las curvas y mantener la estabilidad.

No nos hemos centrado únicamente en conseguir la mayor velocidad instantánea, ya que las correcciones excesivas pueden terminar provocando pérdidas de línea y aumentando el tiempo de vuelta.

---

## 9. Control de los motores

El coche dispone de cuatro motores DC, agrupados en dos lados.

El grupo A corresponde a los motores de la derecha y el grupo B a los motores de la izquierda.

Los pines utilizados son:

| Pin | Función |
| --- | --- |
| 3 | Habilitación de la controladora de motores |
| 7 | Dirección de los motores derechos |
| 5 | PWM de los motores derechos |
| 8 | Dirección de los motores izquierdos |
| 6 | PWM de los motores izquierdos |

Hemos implementado diferentes funciones para facilitar el control de los motores.

La función principal utilizada durante el seguimiento de línea es `setMotors()`:

```cpp
void setMotors(int izquierda, int derecha) {

    digitalWrite(PIN_Motor_AIN_1, HIGH);

    analogWrite(PIN_Motor_PWMA,
                (long)derecha * velLimite / 255);

    digitalWrite(PIN_Motor_BIN_1, HIGH);

    analogWrite(PIN_Motor_PWMB,
                (long)izquierda * velLimite / 255);
}
```

Esta función permite controlar de manera independiente la velocidad de ambos lados del coche.

Para detener el robot utilizamos:

```cpp
void motorsStop() {
    analogWrite(PIN_Motor_PWMA, 0);
    analogWrite(PIN_Motor_PWMB, 0);
}
```

Aunque también hemos definido funciones para realizar movimientos hacia atrás y giros sobre el propio eje, en el comportamiento final de seguimiento y recuperación de línea utilizamos principalmente velocidades distintas en cada lado, manteniendo el sentido de avance.

---

## 10. Recuperación de la línea perdida

Además del seguimiento habitual, hemos implementado un comportamiento de recuperación para aquellas situaciones en las que los tres sensores dejan de detectar la línea.

Para ello utilizamos una variable llamada `ultimoLado`:

```cpp
int ultimoLado = 0;
```

Esta variable almacena el último lado en el que se ha detectado la línea.

Si se detecta hacia la izquierda, guarda el valor -1. Si se detecta hacia la derecha, guarda el valor 1.

```cpp
if (l && !r)
    ultimoLado = -1;

else if (r && !l)
    ultimoLado = 1;
```

Cuando los tres sensores pierden la línea, aprovechamos esta información para intentar recuperarla.

Si la última vez que vimos la línea estaba a la izquierda, detenemos los motores izquierdos y mantenemos los derechos en movimiento.

Si estaba a la derecha, hacemos lo contrario.

Los valores que utilizamos durante la recuperación son:

```cpp
int VEL_LENTA_EXT = 255;
int VEL_LENTA_INT = 0;
```

El comportamiento queda de la siguiente manera:

```cpp
if (!l && !m && !r) {

    if (ultimoLado < 0) {

        setMotors(VEL_LENTA_INT,
                  VEL_LENTA_EXT);

        errorAnterior = -2;

    } else if (ultimoLado > 0) {

        setMotors(VEL_LENTA_EXT,
                  VEL_LENTA_INT);

        errorAnterior = 2;

    } else {

        setMotors(VEL_LENTA_EXT,
                  VEL_LENTA_EXT);
    }

    return;
}
```

La idea es sencilla: si sabemos hacia qué lado se encontraba la línea antes de perderla, lo más razonable es intentar buscarla en esa dirección.

Esto nos permite reaccionar inmediatamente cuando desaparece la línea de los sensores, sin tener que esperar a enviar ningún mensaje de comunicación.

En caso de no disponer de información sobre el último lado detectado, ambos grupos de motores avanzan.

### 10.1. Confirmación de pérdida y recuperación

No queríamos que una única lectura incorrecta provocase el envío inmediato de un mensaje indicando que el coche había perdido la línea.

Por ello hemos introducido dos contadores:

```cpp
const int TICKS_LINEA_PERDIDA = 6;
const int TICKS_LINEA_ENCONTRADA = 2;
```

Para confirmar la pérdida de línea deben producirse seis lecturas consecutivas en las que ninguno de los tres sensores la detecte.

Esto corresponde aproximadamente a una décima de segundo con la periodicidad de nuestra tarea de control.

Sin embargo, la maniobra de recuperación comienza desde la primera lectura sin línea. Las seis lecturas se utilizan para confirmar el evento y notificarlo mediante MQTT, no para retrasar el movimiento de búsqueda.

Una vez confirmada una pérdida, exigimos dos lecturas consecutivas con línea visible para considerarla recuperada.

De esta manera evitamos generar demasiados mensajes cuando se producen pequeñas pérdidas momentáneas de la señal de los sensores.

La versión implementada no incorpora un temporizador específico que interrumpa la recuperación después de cinco segundos, por lo que sería un aspecto a tener en cuenta como posible mejora.

---

## 11. Gestión de eventos mediante una cola

Una de las cuestiones que queríamos evitar era que los mensajes de pérdida y recuperación de línea se enviasen desordenados o que algún evento se sobrescribiese antes de poder ser comunicado.

La tarea de control tiene una prioridad superior a la tarea de comunicación, por lo que pueden producirse varios eventos antes de que `taskSerial` tenga oportunidad de procesarlos.

Para gestionar esta situación hemos implementado un pequeño buffer que funciona como una cola FIFO.

```cpp
#define N_EV 8

volatile int evBuf[N_EV];
volatile int numEv = 0;
```

Los dos tipos de eventos que almacenamos son:

```cpp
#define EV_PERDIDA     1
#define EV_ENCONTRADA  2
```

Cuando la tarea de control detecta un evento, utiliza la función:

```cpp
void pushEvento(int ev) {

    taskENTER_CRITICAL();

    if (numEv < N_EV) {
        evBuf[numEv] = ev;
        numEv++;
    }

    taskEXIT_CRITICAL();
}
```

Posteriormente, la tarea de comunicación realiza una copia de los eventos almacenados y vacía el buffer.

Esta operación también se realiza dentro de una sección crítica.

Una vez copiados, los eventos se procesan fuera de la sección crítica, siguiendo el mismo orden en el que se produjeron.

Al detectar una pérdida de línea enviamos:

- LINE_LOST.
- INIT_LINE_SEARCH.

Al recuperarla enviamos:

- LINE_FOUND.
- STOP_LINE_SEARCH.

También utilizamos una variable booleana denominada `perdidaEnviada`, que nos permite comprobar si anteriormente se ha notificado una pérdida.

Esto evita enviar `LINE_FOUND` cuando no existe un mensaje `LINE_LOST` previo.

Hemos implementado una cola propia de tamaño fijo, en lugar de utilizar una cola nativa de FreeRTOS.

Su principal limitación es que, si se alcanzan los ocho eventos pendientes, los nuevos eventos no se añaden hasta que vuelva a existir espacio disponible.

Para aumentar la robustez en una versión futura, se podría utilizar una cola de FreeRTOS o incorporar un contador de desbordamientos.

---

## 12. Detección de obstáculos mediante ultrasonidos

Para detectar el final del circuito utilizamos el sensor de ultrasonidos situado en la parte delantera del coche.

Los pines empleados son:

```cpp
#define TRIG_PIN 13
#define ECHO_PIN 12
```

El funcionamiento consiste en generar un pulso mediante el pin TRIG y medir cuánto tiempo tarda en regresar el eco.

```cpp
digitalWrite(TRIG_PIN, LOW);
delayMicroseconds(2);

digitalWrite(TRIG_PIN, HIGH);
delayMicroseconds(10);

digitalWrite(TRIG_PIN, LOW);
```

Posteriormente medimos la duración del pulso recibido:

```cpp
unsigned long duration =
    pulseIn(ECHO_PIN, HIGH, 6000);
```

Hemos establecido un tiempo máximo de espera de 6000 microsegundos para evitar que una medición sin respuesta mantenga la tarea bloqueada durante demasiado tiempo.

Si no recibimos ningún eco válido, devolvemos -1.

La distancia se calcula utilizando la velocidad del sonido:

```cpp
const float V_SOUND_AIR = 0.0343f;

return duration * V_SOUND_AIR / 2.0f;
```

Dividimos entre dos porque el tiempo medido corresponde al trayecto de ida y vuelta de la onda ultrasónica.

El resultado obtenido está expresado en centímetros.

### 12.1. Distancia de parada e inercia del coche

El enunciado establece que el coche debe quedar detenido entre 5 y 8 centímetros antes del obstáculo.

Sin embargo, uno de los aspectos que tuvimos que tener en cuenta durante las pruebas es que el coche no se detiene instantáneamente cuando enviamos un PWM igual a cero.

Debido a la velocidad a la que circula y a su propia inercia, continúa avanzando durante un pequeño intervalo después de ordenar la parada.

Si diésemos la orden de detenerse exactamente a 5 o 8 centímetros, el coche podría recorrer una distancia adicional y terminar demasiado cerca del obstáculo.

Por este motivo establecimos la distancia de parada en 15 centímetros:

```cpp
const float DIST_PARADA = 15.0f;
```

Cuando se alcanza esta distancia, la tarea de control ejecuta:

```cpp
else if (d > 0 && d <= DIST_PARADA) {

    motorsStop();

    estado = PARADO;
}
```

Así anticipamos la orden de parada para compensar la distancia adicional recorrida por la inercia del coche.

También dejamos preparada una lógica que permite limitar la velocidad al aproximarse al obstáculo:

```cpp
const float DIST_FRENADO = 30.0f;
const int VEL_APROX = 255;
```

En la configuración final utilizada, el límite de aproximación permanece en 255, por lo que no se aplica una reducción adicional de PWM antes de la orden de parada.

La distancia de activación de la parada se ha seleccionado mediante pruebas con el coche para intentar conseguir que su posición final se encuentre dentro del intervalo solicitado.

---

## 13. Indicador LED RGB

El LED RGB nos ha resultado útil para conocer rápidamente el estado de los sensores infrarrojos durante las pruebas.

Según el enunciado, el LED debe mostrar color verde cuando cualquiera de los tres sensores esté detectando la línea y rojo cuando ninguno de ellos consiga detectarla.

Para controlar el LED hemos utilizado la librería FastLED.

```cpp
#define PIN_LED 4
#define NUM_LEDS 1
```

La función encargada de actualizar el LED es:

```cpp
void actualizarLed(bool hayLinea) {

    static int anterior = -1;

    if ((int)hayLinea == anterior)
        return;

    anterior = hayLinea;

    leds[0] = hayLinea ?
              CRGB::Green : CRGB::Red;

    FastLED.show();
}
```

Hemos añadido una variable que almacena el estado anterior del LED para evitar actualizarlo continuamente cuando el color no ha cambiado.

De esta manera reducimos llamadas innecesarias a `FastLED.show()` dentro de la tarea de control.

El LED cambia de color directamente según las lecturas actuales de los sensores, independientemente de los contadores utilizados para confirmar los eventos de pérdida y recuperación de línea.

---

## 14. Comunicación serie entre Arduino UNO y ESP32

Para comunicar las dos placas hemos utilizado una comunicación serie UART bidireccional.

Ambas trabajan a una velocidad de 115200 baudios.

En el Arduino UNO inicializamos el puerto mediante:

```cpp
Serial.begin(115200);
```

En el ESP32 utilizamos dos interfaces serie.

```cpp
Serial.begin(115200);

Serial2.begin(115200,
              SERIAL_8N1,
              RXD2,
              TXD2);
```

Los pines utilizados por UART2 en el ESP32 son:

```cpp
#define RXD2 33
#define TXD2 4
```

La configuración `SERIAL_8N1` indica que utilizamos ocho bits de datos, sin bit de paridad y con un bit de parada.

La interfaz `Serial` del ESP32 permite mostrar mensajes de depuración, mientras que `Serial2` se utiliza para intercambiar información con el Arduino.

Para que esta comunicación funcione, el interruptor de la placa de expansión debe estar situado en la posición CAM durante el funcionamiento del robot.

### 14.1. Protocolo utilizado

Hemos utilizado un protocolo sencillo basado en mensajes de texto en formato JSON.

Cada mensaje ocupa una línea y termina con un salto de línea.

Por ejemplo:

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "START_LAP"
}
```

Utilizamos el salto de línea como delimitador para que el ESP32 pueda identificar dónde termina cada mensaje.

El ESP32 recibe los caracteres individualmente y los almacena en un buffer:

```cpp
String bufferSerie = "";
```

Cuando detecta el carácter de salto de línea `\n`, considera que ha recibido un mensaje completo.

Antes de publicarlo, utiliza `trim()` para eliminar caracteres sobrantes al principio y al final del mensaje.

Finalmente publica el contenido recibido en el servidor MQTT y vacía el buffer para poder recibir el siguiente mensaje.

Hemos elegido este protocolo porque resulta fácil de implementar y depurar, permite visualizar directamente los mensajes intercambiados y no requiere transmitir estructuras de datos binarias.

Tampoco es necesario que el ESP32 vuelva a construir el JSON, puesto que el Arduino ya se encarga de generar el mensaje completo.

---

## 15. Sincronización del comienzo de la vuelta

Uno de los requisitos de la práctica es que el robot no puede empezar a moverse hasta que tenga conexión WiFi y esté conectado al servidor MQTT.

Para cumplirlo hemos implementado un pequeño mecanismo de confirmación entre las dos placas.

Inicialmente, el Arduino se encuentra en estado `ESPERANDO`.

Mientras tanto, el ESP32 realiza la conexión WiFi y posteriormente se conecta al servidor MQTT.

Una vez que ambas conexiones se han establecido correctamente, el ESP32 envía:

```cpp
Serial2.println("OK");
```

La tarea de comunicación del Arduino permanece esperando este mensaje:

```cpp
while (!llegaOK())
    vTaskDelay(1);
```

La función `llegaOK()` lee los caracteres del puerto serie y comprueba si ha recibido consecutivamente los caracteres O y K.

Cuando recibe la confirmación, registra el instante de inicio, envía el mensaje `START_LAP` y modifica el estado del coche:

```cpp
unsigned long inicioVuelta = millis();

enviar("START_LAP");

estado = CORRIENDO;
```

El flujo de funcionamiento es el siguiente:

```text
ESP32                         Arduino UNO
  |                                |
Conexión WiFi                 Estado ESPERANDO
  |                                |
Conexión MQTT                 Motores parados
  |                                |
  |------------ OK --------------->|
  |                                |
  |<--------- START_LAP -----------|
  |                                |
Publicación MQTT              Estado CORRIENDO
```

De esta manera evitamos que el robot inicie el recorrido antes de haber establecido las comunicaciones necesarias.

La confirmación se realiza al comenzar la vuelta. No hemos implementado una confirmación individual de recepción para cada mensaje posterior.

---

## 16. Conexión WiFi

El ESP32 utiliza `WiFi.begin(WLAN_SSID, WLAN_PASS)` y comprueba cada 500 ms si `WiFi.status()` es igual a `WL_CONNECTED`.

Cuando consigue conexión pasa a conectarse al servidor MQTT.

```cpp
WiFi.begin(WLAN_SSID, WLAN_PASS);

while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
}
```

Durante las pruebas, eduroam no siempre nos ofrecía la estabilidad que necesitábamos.

Como el robot no puede empezar la vuelta hasta que ambas comunicaciones estén establecidas, decidimos utilizar el punto de acceso WiFi de un teléfono móvil.

Así disponíamos de una red bajo nuestro control y podíamos realizar las pruebas sin depender tanto de la red de la universidad.

Por motivos de seguridad, no incluimos la contraseña del punto de acceso en esta publicación.

---

## 17. Comunicación MQTT

Para la parte de comunicación IoT hemos utilizado el protocolo MQTT junto con la librería Adafruit MQTT.

Los datos proporcionados en el enunciado para acceder al servidor son los siguientes:

| Parámetro | Valor |
| --- | --- |
| Servidor MQTT | 193.147.79.117 |
| Puerto | 21883 |
| ID del equipo | 11 |
| Topic | /SETR/2026/11/ |

En el ESP32 realizamos la configuración mediante:

```cpp
#define MQTT_SERVER     "193.147.79.117"
#define MQTT_SERVERPORT 21883
#define TEAM_ID         "11"
#define MQTT_TOPIC      "/SETR/2026/" TEAM_ID "/"
```

Creamos los objetos necesarios para gestionar la conexión y la publicación de mensajes:

```cpp
WiFiClient client;

Adafruit_MQTT_Client mqtt(
    &client,
    MQTT_SERVER,
    MQTT_SERVERPORT
);

Adafruit_MQTT_Publish robotPub =
    Adafruit_MQTT_Publish(&mqtt, MQTT_TOPIC);
```

El Arduino no tiene que gestionar directamente la comunicación MQTT.

Simplemente genera los diferentes mensajes JSON y los envía por UART.

El ESP32 recibe cada mensaje y lo publica mediante:

```cpp
robotPub.publish(bufferSerie.c_str());
```

Esto nos permite tener separada la parte de generación de mensajes de la parte de comunicación con el servidor.

### 17.1. Mantenimiento de la conexión

Hemos implementado una función llamada `MQTT_connect()` que comprueba si la conexión se encuentra activa.

Si el cliente ya está conectado, la función termina inmediatamente.

Si se ha perdido la conexión, intenta establecerla nuevamente.

En caso de error, espera cinco segundos antes de realizar otro intento.

También hemos implementado un mecanismo de mantenimiento de conexión mediante la función `mqtt.ping()`.

Cuando transcurren diez segundos sin una publicación correcta o una comprobación anterior, el ESP32 realiza esta operación para verificar la conexión con el servidor.

Si falla, se desconecta para intentar establecerla nuevamente.

Este mecanismo es independiente de los mensajes PING que exige la práctica cada cuatro segundos.

Los mensajes PING de la práctica contienen información sobre el tiempo de vuelta, mientras que `mqtt.ping()` se utiliza para comprobar el estado de la conexión MQTT.

La reconexión permite intentar recuperar el servicio si se produce un fallo, aunque la versión actual no almacena los mensajes que no han podido publicarse para reenviarlos posteriormente.

---

## 18. Mensajes enviados mediante MQTT

Los mensajes utilizan JSON. Para evitar repetir código, la función `cabecera()` genera los campos comunes `team_name`, `id` y `action`.

Las diferentes versiones de `enviar()` añaden los campos numéricos necesarios.

Todos nuestros mensajes contienen el nombre de equipo `HondaCivic` y el identificador `11` como cadenas de texto.

Las acciones implementadas son:

| Acción | Cuándo se envía | Campo adicional |
| --- | --- | --- |
| START_LAP | Una única vez, justo antes de iniciar la vuelta, después del OK del ESP32. | — |
| PING | Al comenzar la vuelta y aproximadamente cada 4 s. | `time` (ms) |
| LINE_LOST | Cuando se confirma la pérdida de línea. | — |
| INIT_LINE_SEARCH | Después de LINE_LOST. | — |
| LINE_FOUND | Al recuperar la línea, si antes se notificó una pérdida. | — |
| STOP_LINE_SEARCH | Después de LINE_FOUND, al finalizar la búsqueda. | — |
| OBSTACLE_DETECTED | Al detectar el obstáculo final y ordenar la parada. | `distance` (cm) |
| END_LAP | Una sola vez al terminar el recorrido. | `time` (ms) |
| VISIBLE_LINE | Al finalizar la vuelta. | `value` (%) |

### 18.1. Formato de los mensajes

Un ejemplo sin campos adicionales:

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "START_LAP"
}
```

Los mensajes que contienen información adicional conservan exactamente los mismos campos comunes.

Por ejemplo, un mensaje PING:

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "PING",
    "time": 0
}
```

Mensaje de detección de obstáculo:

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "OBSTACLE_DETECTED",
    "distance": 7
}
```

Mensaje de finalización de la vuelta:

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "END_LAP",
    "time": 8600
}
```

Mensaje de porcentaje de línea visible:

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "VISIBLE_LINE",
    "value": 98.50
}
```

Cada objeto es un mensaje independiente. Los saltos de línea dentro de los ejemplos son únicamente para facilitar su lectura, puesto que por UART cada JSON se transmite en una sola línea.

Los valores numéricos son ilustrativos y no proceden de una captura del servidor.

### 18.2. Periodicidad de los PING

Hemos establecido:

```cpp
const unsigned long INTERVALO_PING = 4000;
```

La tarea de comunicación consulta el tiempo transcurrido mediante:

```cpp
millis() - inicioVuelta
```

Genera el primer PING con tiempo 0 y programa los siguientes aproximadamente a los 4000, 8000 ms, etc.

En lugar de utilizar un `delay(4000)`, consultamos los temporizadores en cada iteración.

Así la tarea puede atender los eventos de línea perdida o encontrada mientras espera al siguiente PING.

Como el control tiene prioridad sobre la comunicación, los instantes reales de envío pueden variar ligeramente.

### 18.3. Mensajes finales

Después de ordenar la parada, la tarea de comunicación envía `OBSTACLE_DETECTED`, `END_LAP` y `VISIBLE_LINE`, en ese orden.

El tiempo final se calcula utilizando `millis() - inicioVuelta`.

En la versión actual, el mensaje del obstáculo utiliza la última distancia disponible dividida entre dos.

Como la función del ultrasonido ya devuelve centímetros, el valor comunicado no representa directamente la medición del sensor. Conviene contrastar esta distancia con una medición real una vez detenido el coche.

---

## 19. Cálculo del porcentaje de línea visible

Para obtener esta estadística utilizamos dos contadores:

```cpp
volatile unsigned int lecturasTotal = 0;
volatile unsigned int lecturasLinea = 0;
```

Durante el estado de carrera, incrementamos el contador de lecturas totales en cada ejecución del comportamiento de control de línea.

Si alguno de los sensores detecta la línea, incrementamos también el contador de lecturas con línea visible.

```cpp
lecturasTotal++;

if (hayLinea)
    lecturasLinea++;
```

Al finalizar la vuelta calculamos:

```text
Porcentaje de línea visible =
    lecturas con línea / lecturas totales × 100
```

Por ejemplo, si durante una vuelta se realizan 500 lecturas y en 490 de ellas se detecta la línea, el porcentaje obtenido sería del 98 %.

Para enviar el resultado con dos cifras decimales utilizamos operaciones con números enteros.

Multiplicamos el número de lecturas con línea por 10000 y dividimos entre el total, incluyendo un pequeño ajuste para redondear el resultado.

Esto nos permite generar el campo numérico del JSON con dos decimales sin necesitar una conversión de texto de números en coma flotante para esta estadística.

También comprobamos que el número total de lecturas sea mayor que cero antes de realizar la división.

---

## 20. Simulador y herramientas de ayuda

Desarrollamos un pequeño simulador con ayuda de Claude para disponer de una primera referencia del comportamiento sigue líneas antes de realizar todos los ajustes sobre el coche físico.

Nos permitía comprobar si nuestro planteamiento era capaz de seguir el recorrido y completar una vuelta.

Sin embargo, al pasar al robot real nos encontramos con diferencias bastante considerables, lo que se conoce como **Sim-to-Real**.

Es difícil reproducir exactamente factores como:

- La inercia del coche.
- El agarre de las ruedas.
- Las características de los motores.
- Los retardos del sistema.
- Las lecturas reales de los sensores infrarrojos.

El simulador nos sirvió como punto de partida, pero los parámetros definitivos del PID se obtuvieron realizando numerosas pruebas directamente sobre el coche.

En cuanto al uso de IA, utilizamos Claude para desarrollar la herramienta de simulación. No utilizamos otras herramientas de IA para desarrollar el programa de control.

Posteriormente hemos utilizado ChatGPT como apoyo para revisar, ordenar y redactar esta documentación a partir del código y de nuestras pruebas.

---

## 21. Pruebas, problemas encontrados y soluciones

### 21.1. Ajuste del PID en el circuito

La parte a la que más tiempo hemos dedicado ha sido el ajuste del controlador sobre el coche real.

Algunas configuraciones funcionaban bien en rectas, pero al llegar a las curvas provocaban correcciones excesivas y zigzagueos.

Realizamos numerosas pruebas modificando Kp, Ki y Kd hasta encontrar un equilibrio entre velocidad de avance, capacidad de reacción y estabilidad.

El simulador nos ayudó a partir de una idea inicial, pero las diferencias con el comportamiento físico nos obligaron a reajustar los parámetros.

Finalmente conseguimos una configuración con la que el coche completa correctamente las vueltas.

### 21.2. Pruebas de comunicación MQTT

Ante la inestabilidad de eduroam, utilizamos el punto de acceso del móvil.

Para comprobar los mensajes publicados desde el coche utilizamos Mosquitto mediante el siguiente comando:

```bash
mosquitto_sub -h 193.147.79.117 \
-p 21883 -t "/SETR/2026/11/#" -v
```

Este comando permite suscribirse al topic de nuestro equipo y visualizar en tiempo real los mensajes y su orden.

El comodín `#` permite recibir también los mensajes de posibles subtopics.

No hemos conservado capturas de la terminal correspondientes a estas pruebas.

### 21.3. Pruebas de detección de obstáculos

Comprobamos que el coche sigue desplazándose durante un pequeño intervalo después de ordenar la parada debido a su inercia.

Por ello anticipamos la orden estableciendo el umbral en 15 cm, con el objetivo de que la posición final esté dentro del intervalo de 5 a 8 cm solicitado.

---

## 22. Resultados obtenidos

Tras realizar las pruebas y ajustar el PID, hemos conseguido que el coche complete correctamente el circuito.

| Resultado | Tiempo |
| --- | ---: |
| Menor tiempo observado | 8,6 segundos |
| Mayor tiempo observado en el intervalo habitual | 8,9 segundos |
| Diferencia entre ambos | 0,3 segundos |

Nos ha llamado la atención que, utilizando exactamente el mismo código y los mismos parámetros, el coche no siempre tarda lo mismo en completar la vuelta.

Las pequeñas diferencias podrían deberse a la carga de la batería, a la posición inicial, al agarre de las ruedas o a las correcciones realizadas por el controlador.

No hemos medido estos factores individualmente, por lo que no podemos determinar la causa concreta.

Los tiempos observados quedan bastante por debajo del límite de 20 segundos establecido en el enunciado.

Además, hemos integrado el seguimiento y recuperación de línea, la detección de obstáculos, la indicación mediante el LED y la comunicación IoT con todos los tipos de mensajes solicitados.

---

## 23. Conclusiones

Esta práctica nos ha permitido aplicar conceptos de planificación de tareas, prioridades, acceso a recursos compartidos y comunicación entre sistemas empotrados.

FreeRTOS nos ha ayudado a organizar el programa, mientras que la separación entre Arduino y ESP32 permite independizar el control del coche de las comunicaciones.

Una de las principales conclusiones ha sido la importancia de probar directamente sobre el sistema real.

Aunque el simulador nos sirvió como punto de partida, los ajustes finales del PID fueron necesarios para conseguir un buen equilibrio entre estabilidad y velocidad.

Estamos satisfechos con el resultado obtenido: el coche consigue completar el circuito en aproximadamente 8,6-8,9 segundos integrando las diferentes funcionalidades de la práctica.

---

## 24. Referencias y recursos

- [Enunciado oficial de la práctica P4 - FollowLine IoT](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/wikis/P4FollowLine)
- [Documentación de FreeRTOS](https://www.freertos.org/)
- [Documentación de Arduino](https://docs.arduino.cc/)
- [Librería Arduino FreeRTOS](https://github.com/feilipu/Arduino_FreeRTOS_Library)
- [Librería FastLED](https://github.com/FastLED/FastLED)
- [Librería Adafruit MQTT](https://github.com/adafruit/Adafruit_MQTT_Library)
- [Mosquitto](https://mosquitto.org/)
- [Claude, para el simulador]
