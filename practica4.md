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

En esta cuarta práctica hemos trabajado con un coche autónomo cuyo objetivo principal es completar un circuito siguiendo una línea negra en el menor tiempo posible, intentando no perderla durante el recorrido y deteniéndose correctamente al detectar el obstáculo situado al final.

Además del comportamiento sigue líneas, la práctica incluye una parte de comunicaciones en la que el robot debe informar de lo que está ocurriendo durante la vuelta mediante MQTT.

Desde el principio decidimos realizar la implementación utilizando FreeRTOS, ya que nos permitía separar las diferentes funcionalidades del coche en tareas independientes y asignarles prioridades según su importancia.

Uno de nuestros objetivos ha sido conseguir que la parte de comunicaciones interfiera lo menos posible en la conducción del robot. De poco serviría tener una comunicación funcionando perfectamente si el coche pierde la línea cada vez que tiene que enviar un mensaje.

Para el seguimiento de la línea hemos utilizado un controlador PID, junto con un comportamiento adicional de recuperación de línea en caso de que ninguno de los sensores infrarrojos consiga detectarla.

Finalmente, después de realizar diferentes pruebas y ajustar los parámetros del controlador, hemos conseguido completar el circuito en tiempos comprendidos aproximadamente entre los 8,6 y los 8,9 segundos.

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

Hemos dividido el funcionamiento del robot entre las dos placas de las que dispone: Arduino UNO y ESP32.

El Arduino UNO se encarga de toda la parte relacionada directamente con el movimiento del coche. Recibe información de los sensores, calcula las velocidades de los motores, controla el LED y genera los mensajes correspondientes a los diferentes eventos que ocurren durante el recorrido.

Por otro lado, el ESP32 se encarga de establecer y mantener la conexión WiFi, conectarse al servidor MQTT y publicar los mensajes que recibe del Arduino.

Ambas placas se comunican mediante el puerto serie.

El esquema general de nuestra implementación es el siguiente:

```
 Sensores infrarrojos        Sensor de ultrasonidos
           |                          |
           +------------+-------------+
                        |
                  Arduino UNO
                    FreeRTOS
                        |
           +------------+-------------+
           |                          |
      Control PID                Generación de
           |                     mensajes JSON
        Motores                       |
                                      | UART
                                      |
                                   ESP32
                                      |
                                     WiFi
                                      |
                                Servidor MQTT
```

Esta separación nos permite que el Arduino esté centrado principalmente en el control del coche, mientras que el ESP32 se ocupa de la parte de red.

De esta manera, operaciones como conectarse al servidor MQTT o intentar recuperar una conexión perdida no tienen que ejecutarse directamente dentro del controlador de los motores.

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

Uno de los aspectos que hemos tenido que tener en cuenta al utilizar FreeRTOS es que varias tareas necesitan acceder a determinados datos compartidos.

Por ejemplo, la tarea de ultrasonidos modifica la variable `distance`, mientras que la tarea de control necesita consultar continuamente su valor para saber si debe detener el coche.

En un Arduino UNO, una variable de tipo `float` ocupa varios bytes, por lo que su lectura o escritura no tiene por qué realizarse mediante una única operación indivisible.

Si una tarea fuese interrumpida mientras modifica dicha variable, otra podría llegar a leer un valor parcialmente actualizado.

Para evitarlo hemos utilizado secciones críticas.

La tarea de ultrasonidos actualiza la distancia de la siguiente manera:

```cpp
taskENTER_CRITICAL();

distance = d;

taskEXIT_CRITICAL();
```

La tarea de control realiza una copia de ese valor utilizando el mismo mecanismo:

```cpp
taskENTER_CRITICAL();

float d = distance;

taskEXIT_CRITICAL();
```

De esta forma protegemos el acceso al dato compartido.

También utilizamos secciones críticas para gestionar los eventos de pérdida y recuperación de línea y para obtener una copia de las estadísticas al finalizar la vuelta.

Hemos intentado que estas secciones críticas sean lo más cortas posible. Dentro de ellas solamente realizamos las operaciones necesarias sobre las variables compartidas, dejando fuera operaciones más costosas como el envío de mensajes por el puerto serie.

---

## 6. Estados de funcionamiento del robot

Para organizar las diferentes fases de funcionamiento del coche hemos definido tres estados:

```cpp
enum Estado {
    ESPERANDO,
    CORRIENDO,
    PARADO
};
```

### ESPERANDO

Es el estado inicial del robot.

Durante este estado, los motores permanecen detenidos hasta que el ESP32 confirme que ha conseguido conectarse tanto a la red WiFi como al servidor MQTT.

### CORRIENDO

El coche comienza a seguir la línea.

Durante este estado se ejecuta el controlador PID, se generan los mensajes PING y se registran los eventos y estadísticas del recorrido.

### PARADO

Se alcanza cuando el sensor de ultrasonidos detecta el obstáculo final dentro de la distancia de parada establecida.

En este momento se establece el PWM de ambos grupos de motores a cero y se envían los mensajes correspondientes al final de la vuelta.

```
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

Esta máquina de estados nos permite asegurarnos de que el coche no siga moviéndose después de haber finalizado el recorrido.

---

## 7. Seguimiento de línea mediante sensores infrarrojos

El coche dispone de tres sensores infrarrojos situados en su parte inferior:

- Sensor izquierdo.
- Sensor central.
- Sensor derecho.

Los pines utilizados son:

```cpp
#define PIN_ITR20001_LEFT   A2
#define PIN_ITR20001_MIDDLE A1
#define PIN_ITR20001_RIGHT  A0
```

En cada ejecución de la tarea de control realizamos una lectura analógica de los tres sensores:

```cpp
int l = analogRead(PIN_ITR20001_LEFT);
int m = analogRead(PIN_ITR20001_MIDDLE);
int r = analogRead(PIN_ITR20001_RIGHT);
```

Estas lecturas pueden tomar valores comprendidos entre 0 y 1023.

En nuestra implementación hemos utilizado un umbral de 900 para distinguir cuándo un sensor se encuentra sobre la línea:

```cpp
int UMBRAL = 900;
```

Consideramos que el coche está detectando la línea si al menos uno de los sensores supera dicho umbral:

```cpp
bool hayLinea = (l >= UMBRAL ||
                 m >= UMBRAL ||
                 r >= UMBRAL);
```

Aunque los sensores se leen de manera analógica, finalmente clasificamos sus lecturas en función del umbral para determinar la posición relativa de la línea.

Esta solución nos permite trabajar con un conjunto reducido de situaciones y calcular un error de posición sencillo para el controlador PID.

Una posible mejora sería aprovechar directamente la intensidad de las tres lecturas analógicas para obtener una estimación continua de la posición de la línea, en lugar de trabajar únicamente con posiciones discretas.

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

```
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

En nuestra implementación la componente integral tiene un peso bastante reducido en comparación con las otras dos.

Esto se debe a que nos interesa principalmente conseguir una respuesta rápida a los cambios de dirección del circuito.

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

El ajuste de los parámetros ha sido una de las partes más laboriosas de la práctica.

Aunque sobre el papel el funcionamiento del PID es relativamente sencillo, al aplicarlo directamente sobre el coche aparecen diferentes factores que afectan a su comportamiento.

Durante las pruebas nos encontramos con situaciones en las que el robot seguía correctamente las rectas, pero al llegar a determinadas curvas comenzaba a realizar demasiadas correcciones.

Esto provocaba que el coche zigzaguease y que, en algunas situaciones, pudiese terminar perdiendo la línea.

Para solucionarlo hemos realizado numerosas pruebas modificando los valores de Kp, Ki y Kd hasta encontrar una combinación que nos permitiese completar el circuito a una velocidad elevada sin que el coche oscilase demasiado.

Hemos intentado encontrar un equilibrio entre varios aspectos:

- Velocidad en las rectas.
- Capacidad de reacción al entrar en una curva.
- Estabilidad durante el seguimiento.
- Reducción de las oscilaciones.
- Capacidad para mantenerse dentro del circuito.

No nos hemos centrado únicamente en conseguir la mayor velocidad instantánea posible, ya que una configuración demasiado agresiva puede hacer que el coche pierda la línea y termine tardando más en completar la vuelta.

Los parámetros definitivos han sido los que mejor comportamiento nos han ofrecido durante las pruebas realizadas con el coche real.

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
{"team_name":"HondaCivic","id":"11","action":"START_LAP"}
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

```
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

El ESP32 se encarga de conectar el coche a una red WiFi que le permita acceder al servidor MQTT.

Inicialmente valoramos utilizar la red eduroam de la universidad, pero durante las pruebas no siempre nos ofrecía la estabilidad que necesitábamos.

Esto nos dificultaba realizar pruebas de manera seguida, ya que dependíamos de que se estableciese correctamente la conexión antes de poder empezar cada vuelta.

Finalmente decidimos utilizar el punto de acceso WiFi de un teléfono móvil.

De esta forma disponíamos de una red bajo nuestro control y podíamos realizar las pruebas sin depender tanto del funcionamiento de la red de la universidad.

La conexión se realiza mediante:

```cpp
WiFi.begin(WLAN_SSID, WLAN_PASS);

while (WiFi.status() != WL_CONNECTED) {

    delay(500);

    Serial.print(".");
}
```

Una vez conectado a la red WiFi, el ESP32 continúa con la conexión al servidor MQTT.

Por motivos de seguridad, no incluimos en esta publicación la contraseña utilizada para conectarnos a nuestro punto de acceso.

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

Todos los mensajes utilizan el formato JSON establecido en el enunciado.

En el Arduino hemos desarrollado diferentes funciones para generar los mensajes de manera reutilizable.

Por ejemplo, la función `cabecera()` se encarga de escribir los campos comunes:

- Nombre del equipo.
- Identificador.
- Acción.

Posteriormente utilizamos distintas versiones de la función `enviar()` dependiendo de si el mensaje necesita algún campo adicional.

Esto nos permite evitar repetir la estructura completa del JSON cada vez que tenemos que enviar un mensaje.

Los siguientes ejemplos muestran el formato generado por nuestro programa. Los valores numéricos utilizados como ejemplo son ilustrativos y no corresponden a una captura concreta del servidor.

### 18.1. Inicio de vuelta: START_LAP

Se envía una única vez, justo antes de iniciar el comportamiento sigue líneas y después de recibir la confirmación del ESP32.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "START_LAP"
}
```

### 18.2. Mensajes PING

Durante la vuelta se envía un mensaje PING cada cuatro segundos, comenzando con un primer mensaje cuyo tiempo es cero.

```cpp
const unsigned long INTERVALO_PING = 4000;
```

Para controlar cuándo debe enviarse el siguiente mensaje utilizamos `millis()` y el instante de inicio de la vuelta.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "PING",
    "time": 0
}
```

El siguiente mensaje se genera aproximadamente cuatro segundos después:

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "PING",
    "time": 4000
}
```

En lugar de realizar un `delay(4000)`, comprobamos continuamente el tiempo transcurrido.

De esta manera, la tarea de comunicaciones puede seguir gestionando los eventos de línea perdida o encontrada mientras espera al siguiente PING.

Además, el envío de estos mensajes tiene menor prioridad que el comportamiento sigue líneas.

Por ello, el instante real de envío puede presentar pequeñas variaciones respecto al intervalo nominal.

### 18.3. Línea perdida: LINE_LOST

Se envía cuando se confirma que el coche ha perdido la línea.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "LINE_LOST"
}
```

### 18.4. Inicio de búsqueda: INIT_LINE_SEARCH

Se envía después de notificar la pérdida de línea, indicando que el robot se encuentra intentando recuperarla.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "INIT_LINE_SEARCH"
}
```

### 18.5. Línea encontrada: LINE_FOUND

Se envía cuando el coche consigue volver a detectar la línea de manera estable después de haber notificado anteriormente una pérdida.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "LINE_FOUND"
}
```

### 18.6. Fin de búsqueda: STOP_LINE_SEARCH

Indica que ha finalizado el comportamiento de recuperación.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "STOP_LINE_SEARCH"
}
```

### 18.7. Obstáculo detectado: OBSTACLE_DETECTED

Se envía cuando el coche ha recibido la orden de detenerse al detectar el obstáculo final.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "OBSTACLE_DETECTED",
    "distance": 7
}
```

En la versión actual obtenemos la última distancia disponible del sensor y aplicamos una división entre dos antes de incluirla en el mensaje.

Este cálculo es independiente de la distancia utilizada para activar la parada.

Dado que la función de lectura del ultrasonido ya devuelve la distancia en centímetros, el valor comunicado no representa directamente la medición del sensor. Por tanto, es un aspecto que convendría revisar y contrastar con una medición real una vez detenido el coche.

### 18.8. Fin de vuelta: END_LAP

Se envía una única vez al finalizar el recorrido.

Incluye el tiempo transcurrido en milisegundos desde el inicio de la vuelta.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "END_LAP",
    "time": 8600
}
```

El tiempo se calcula utilizando:

```cpp
millis() - inicioVuelta
```

### 18.9. Porcentaje de línea visible: VISIBLE_LINE

Por último, enviamos un mensaje que indica el porcentaje de lecturas durante las cuales el robot ha conseguido detectar la línea.

```json
{
    "team_name": "HondaCivic",
    "id": "11",
    "action": "VISIBLE_LINE",
    "value": 98.50
}
```

Este mensaje es opcional, pero hemos decidido implementarlo porque proporciona información adicional sobre la estabilidad del seguimiento.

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

```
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

Antes de realizar todos los ajustes directamente sobre el coche, desarrollamos un pequeño simulador con ayuda de Claude.

El objetivo del simulador era disponer de una herramienta que nos permitiese tener una primera referencia del comportamiento del algoritmo sigue líneas sin depender continuamente del robot físico.

Nos permitía hacernos una idea de si el planteamiento del controlador era capaz de seguir el recorrido y completar una vuelta.

Esto nos resultó útil como punto de partida para el desarrollo y para entender cómo podían afectar los parámetros del controlador al movimiento del coche.

Sin embargo, al trasladar el comportamiento de la simulación al robot real nos encontramos con una diferencia bastante considerable.

Es lo que habitualmente se conoce como problema de transferencia de la simulación a la realidad, o Sim-to-Real.

Aunque un simulador puede aproximar el comportamiento del sistema, resulta difícil reproducir exactamente todos los factores físicos que intervienen en el movimiento del coche.

Entre estos factores se encuentran:

- La inercia real del vehículo.
- Las características de los motores.
- El agarre de las ruedas sobre la superficie.
- Las posibles diferencias de comportamiento entre los motores.
- Las lecturas reales de los sensores infrarrojos.
- Las irregularidades del entorno.
- Los retardos del sistema.

Por tanto, el simulador nos sirvió principalmente como una primera aproximación.

Los parámetros definitivos del PID se obtuvieron realizando pruebas y ajustes directamente sobre el coche real.

En cuanto al uso de inteligencia artificial, utilizamos Claude como ayuda para desarrollar esta herramienta de simulación. No utilizamos otras herramientas de IA para desarrollar el programa de control del robot.

Posteriormente hemos utilizado ChatGPT como apoyo para revisar, ordenar y redactar la documentación de la práctica, basándonos en nuestro código y en las pruebas que hemos realizado.

---

## 21. Pruebas y depuración

Durante el desarrollo hemos realizado distintas pruebas sobre el coche para comprobar tanto el funcionamiento del seguimiento de línea como el de las comunicaciones.

### 21.1. Pruebas del seguimiento de línea

La parte a la que hemos dedicado más tiempo ha sido al ajuste de los parámetros del PID sobre el circuito real.

Nuestro objetivo era conseguir que el coche pudiese circular a una velocidad elevada sin realizar correcciones excesivas que provocasen oscilaciones.

Durante estas pruebas hemos ido modificando los parámetros del controlador y observando cómo afectaban al comportamiento del robot en las rectas y, especialmente, en las curvas.

Finalmente conseguimos una configuración con la que el coche es capaz de completar el recorrido correctamente y a buena velocidad.

### 21.2. Pruebas de comunicación MQTT

Para comprobar los mensajes publicados por el robot utilizamos Mosquitto desde una terminal.

El comando utilizado es:

```bash
mosquitto_sub -h 193.147.79.117 \
-p 21883 -t "/SETR/2026/11/#" -v
```

Mediante este comando podemos suscribirnos al topic de nuestro equipo y visualizar en tiempo real todos los mensajes publicados.

El carácter `#` permite recibir también los mensajes de los posibles subtopics.

Esto facilita comprobar el orden de los mensajes, los tiempos enviados y los eventos generados por el coche durante la carrera.

Cualquier terminal con acceso al servidor que esté suscrita mediante este comando puede recibir los mensajes publicados por nuestro robot.

No hemos conservado capturas de la terminal correspondientes a estas pruebas.

### 21.3. Pruebas de detección de obstáculos

Otra parte importante de las pruebas ha sido ajustar la distancia a la que el coche recibe la orden de detenerse.

Debido a la inercia del vehículo, la distancia recorrida después de ordenar la parada no es despreciable.

Por ello hemos establecido una distancia de activación de 15 centímetros, intentando que la posición final del coche se encuentre entre los 5 y los 8 centímetros solicitados.

---

## 22. Problemas encontrados durante el desarrollo

### 22.1. Inestabilidad de la conexión WiFi

Uno de los problemas que tuvimos durante el desarrollo estaba relacionado con la conexión a la red WiFi de la universidad.

En determinadas ocasiones la conexión mediante eduroam no funcionaba con la estabilidad que necesitábamos.

Esto dificultaba las pruebas, especialmente porque el robot tiene que esperar hasta que tanto la conexión WiFi como la conexión MQTT se hayan establecido correctamente.

La solución que adoptamos fue utilizar el punto de acceso de nuestro teléfono móvil.

Con ello conseguimos disponer de una red propia para realizar las pruebas, evitando depender tanto del estado de la red de la universidad.

### 22.2. Oscilaciones y zigzagueo del robot

Otro de los principales problemas fue conseguir un buen ajuste del controlador PID.

Al principio, determinadas configuraciones provocaban que el coche realizase correcciones demasiado bruscas y comenzase a zigzaguear.

Este comportamiento era especialmente visible en las curvas, donde el robot debía corregir su trayectoria con rapidez, pero sin llegar a realizar movimientos excesivos.

Para solucionar este problema hemos realizado numerosas pruebas modificando los valores del controlador hasta alcanzar una configuración más estable.

El objetivo ha sido encontrar un equilibrio entre la capacidad de reacción del coche y la estabilidad del seguimiento.

### 22.3. Diferencias entre la simulación y el coche real

Aunque disponíamos de un simulador como herramienta de apoyo, comprobamos que el comportamiento obtenido en simulación no se trasladaba exactamente al coche real.

Al trabajar con el robot físico tuvimos que realizar nuevos ajustes debido a las diferencias existentes entre ambos entornos.

El simulador nos ayudó a partir de una idea inicial, pero las pruebas reales fueron necesarias para determinar los parámetros definitivos.

Esta ha sido una de las partes más interesantes del desarrollo, ya que nos ha permitido comprobar de primera mano que una solución que funciona en simulación no tiene por qué ofrecer exactamente el mismo resultado al aplicarla sobre un sistema físico.

### 22.4. Inercia en la detección del obstáculo final

Otro aspecto que tuvimos que tener en cuenta fue que el coche continúa desplazándose durante un pequeño intervalo después de ordenar la parada de los motores.

Esto hace que la distancia a la que se activa la parada y la distancia final respecto al obstáculo no sean necesariamente iguales.

Para compensarlo decidimos anticipar la orden de parada, estableciendo el umbral en 15 centímetros.

---

## 23. Resultados obtenidos

Tras realizar las diferentes pruebas y ajustar los parámetros del controlador PID, hemos conseguido que el coche complete correctamente el circuito.

Los tiempos que hemos obtenido se encuentran aproximadamente entre los siguientes valores:

| Resultado | Tiempo |
| --- | ---: |
| Menor tiempo observado | 8,6 segundos |
| Mayor tiempo observado en el intervalo habitual | 8,9 segundos |
| Diferencia entre ambos | 0,3 segundos |

Nos ha llamado la atención que, utilizando exactamente el mismo código y los mismos parámetros, el coche no siempre tarda el mismo tiempo en completar la vuelta.

En algunas pruebas hemos conseguido tiempos de aproximadamente 8,6 segundos, mientras que en otras se han acercado más a los 8,9 segundos.

Estas pequeñas diferencias pueden deberse a factores como el nivel de carga de la batería, las condiciones iniciales de colocación del coche, la adherencia de las ruedas o pequeñas variaciones en las correcciones realizadas por el controlador.

No hemos medido individualmente estos factores, por lo que no podemos determinar cuál es la causa concreta de la variación.

A pesar de ello, consideramos que el comportamiento conseguido es satisfactorio, ya que el coche es capaz de realizar la vuelta completa correctamente y los tiempos observados se encuentran bastante por debajo del límite de 20 segundos establecido en el enunciado.

En cuanto a las funcionalidades implementadas, el programa incluye:

- Seguimiento de línea mediante un controlador PID.
- Control independiente de la velocidad de los motores.
- Ejecución mediante tareas de FreeRTOS con distintas prioridades.
- Detección y recuperación de línea perdida.
- Detección del obstáculo final.
- Control del indicador LED RGB.
- Comunicación serie entre Arduino y ESP32.
- Confirmación de conexión antes de iniciar la vuelta.
- Conexión WiFi y comunicación MQTT.
- Generación de los mensajes JSON solicitados.
- Cálculo del porcentaje de línea visible.

---



## 25. Conclusiones

Esta práctica nos ha permitido aplicar de manera conjunta diferentes conceptos trabajados a lo largo de la asignatura, como la planificación de tareas, la asignación de prioridades, el acceso a recursos compartidos y la comunicación entre distintos sistemas empotrados.

El uso de FreeRTOS nos ha permitido organizar el código separando las diferentes funcionalidades del robot y dando prioridad a aquellas que consideramos más importantes para su funcionamiento.

Además, mediante la comunicación entre Arduino y ESP32 hemos podido separar la parte de control del vehículo de la comunicación con el servidor MQTT.

Una de las principales conclusiones que hemos sacado durante el desarrollo es la importancia de realizar pruebas directamente sobre el sistema real.

Aunque partir de un simulador nos ha resultado útil, gran parte del tiempo de desarrollo ha consistido en ajustar los parámetros del controlador sobre el propio coche.

También hemos comprobado que intentar aumentar al máximo la velocidad no siempre es la mejor solución, ya que un comportamiento demasiado brusco puede provocar pérdidas de línea o correcciones innecesarias.

Finalmente hemos conseguido un equilibrio entre velocidad y estabilidad que nos permite completar el recorrido en aproximadamente 8,6-8,9 segundos.

En general estamos satisfechos con el resultado obtenido, tanto por el comportamiento del coche durante las pruebas como por la cantidad de funcionalidades que hemos conseguido integrar en un mismo sistema.

---

## 26. Referencias y recursos

- [Enunciado oficial de la práctica P4 - FollowLine IoT](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/wikis/P4FollowLine)
- [Documentación de FreeRTOS](https://www.freertos.org/)
- [Documentación de Arduino](https://docs.arduino.cc/)
- [Librería Arduino FreeRTOS](https://github.com/feilipu/Arduino_FreeRTOS_Library)
- [Librería FastLED](https://github.com/FastLED/FastLED)
- [Librería Adafruit MQTT](https://github.com/adafruit/Adafruit_MQTT_Library)
- [Mosquitto](https://mosquitto.org/)
