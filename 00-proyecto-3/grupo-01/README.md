# grupo-01

## integrantes

- [19 - Dayana Pañitrur](https://www.github.com/dayanapanitrur)
- [23 - Camila Ramírez](https://www.github.com/Estrabismx)
- [29 - Bianka Vilchez](https://www.github.com/biankavilchez)

## sobre el proyecto

El proyecto consiste en el diseño de un dispositivo sonoro interactivo que permite capturar sonidos del entorno, buscando que la voz sea uno de sus principales registros, para transformarlos mediante distintos efectos y modulaciones. Cada grabación puede ser intervenida y almacenada de forma aleatoria, generando una superposición de capturas. De esta manera, cada nuevo registro se incorpora a los anteriores, transformando progresivamente el sonido bajo una lógica de acumulación y edición irreversible.

A través de este proceso, el dispositivo explora cómo un sonido puede transformar sus características originales hasta volverse irreconocible, dando origen a nuevas composiciones, texturas sonoras o ruidos. La experiencia depende de la participación del usuario, quien interviene en la transformación de los registros y descubre cómo estos cambios modifican su percepción e interpretación. Así, el proyecto busca indagar en cómo un sonido puede cambiar su significado y qué recuerdos o sensaciones puede evocar, incluso cuando su origen deja de ser identificable.

#### ¿Qué es el sonido, la música y el ruido?

Para desarrollar esta investigación, es necesario considerar qué entendemos por sonido, música y ruido, y cómo estos conceptos se relacionan entre sí. A partir de los textos Nunca vi un sonido, de R. Murray Schafer, y El sonido, la música y el ruido, de Federico Miyara, podemos abordar el sonido desde su relación con el entorno, la comunicación y la percepción.

##### R. Murray Schafer – Nunca vi un sonido

Schafer plantea que el sonido forma parte de toda nuestra experiencia del mundo. Cada sonido es único, ocurre en un momento determinado y desaparece, ya que no puede repetirse de manera exactamente idéntica. También destaca que el sonido nos permite reconocer nuestro entorno, incluso aquello que permanece fuera de nuestro campo visual.

##### Federico Miyara – El sonido, la música y el ruido

Miyara plantea que el sonido hace posible el lenguaje formal o simbólico y, por lo tanto, la comunicación entre los seres humanos. Además, permite adquirir información contextual o ambiental sobre el medio en el que nos encontramos.

El autor también plantea que la música es una forma de hacer arte con el sonido. Para comprender esta relación, propone tres componentes generales del arte: estético, semántico y evocativo.

Federico Miyara plantea que el ruido es un sonido no deseado o que interfiere con alguna actividad. Su percepción depende de quien lo escucha y del contexto en que se presenta. Para explicar esta idea, propone una situación en la que dos personas conversan mientras, al fondo, otras dos mantienen una conversación. Es probable que cada grupo perciba la conversación del otro como ruido, ya que interfiere con su propia comunicación. De esta manera, un mismo sonido puede ser información para quien lo produce o escucha intencionalmente, y ruido para quien lo percibe como una interferencia.

##### Componente semántico

Se relaciona con el significado del sonido y su capacidad de comunicar. Una obra puede transmitir ideas o representar algo, aunque su interpretación puede ser ambigua y variar entre quienes la escuchan.

Desde esta perspectiva, surge una interrogante: **¿cuándo un sonido deja de representar aquello que lo originó y comienza a significar algo diferente?**

A partir de estas ideas, comprendemos que el significado de un sonido está relacionado con su origen, pero también con la forma en que se transforma y es percibido. Una grabación puede comenzar siendo reconocible y estar asociada a una voz, un movimiento, el silencio o el ambiente; sin embargo, a medida que se modifica y se acumula con otros registros, puede perder las características que permiten identificar su procedencia y adquirir nuevos significados.

Desde esta perspectiva, entendemos el dispositivo como un medio de exploración en el que cada persona construye su propia interpretación a partir de las transformaciones y el nivel de acumulación alcanzado. Así, un sonido puede dejar de representar aquello que lo originó y comenzar a percibirse como música, ruido, una textura o una nueva composición sonora.


### Interfaz

El dispositivo presenta una interfaz organizada en tres zonas principales: reproducción, grabación y edición, dispuestas de izquierda a derecha para establecer un recorrido visual y facilitar la identificación de sus funciones.

![](./imagenes/interfaz-coreografia.png)

| Zona | Elemento | Función |
|---|---|---|
| **Reproducción** | Parlante | Canal de salida por donde se reproduce el audio. |
| | Pantalla | Visualiza la información de los audios almacenados. |
| | Botón reproducción / Detener | Permite iniciar o detener la reproducción de los audios registrados. |
| | Perilla de volumen | Regula el volumen general de reproducción. |
| **Grabación** | Micrófono | Medio de entrada por donde se captura el sonido. |
| | Botón GRABAR | Activa la captura de sonido durante 10 segundos. |
| | Pantalla | Muestra la cuenta regresiva de grabación. |
| **Edición** | 9 botones de efectos | Permiten seleccionar los nueve efectos disponibles. |
| | 3 perillas | Una por sección, permiten modificar los parámetros de los efectos seleccionados. |
| | 9 luces LED | Indican el estado de cada efecto: disponible, en edición o aplicado. |
| | Control de volumen | Regula el volumen específico del audio grabado. |
| | Botón guardar | Almacena el audio modificado junto con los registros anteriores. |

#### Coreografía

##### 01. Encendido del dispositivo

- Activar el interruptor tipo *switch* para iniciar el sistema. La pantalla muestra el nombre del proyecto como presentación inicial.

##### 02. Zona de reproducción

- Al encender el dispositivo, la pantalla muestra la información de los registros sonoros almacenados, incluyendo la cantidad de audios y sus representaciones gráficas.
- Presionar el botón de reproducción para escuchar los audios acumulados.
- Presionar nuevamente el botón de reproducción para detener
- Girar la perilla de volumen para ajustar la intensidad sonora de la reproducción.

##### 03. Zona de grabación

- Presionar una vez el botón grabar para activar el micrófono e iniciar la captura de un nuevo sonido.
- La pantalla muestra una cuenta regresiva de 10 segundos, durante los cuales el micrófono captura el sonido del entorno.
- Al finalizar la cuenta regresiva, el registro queda almacenado temporalmente y disponible para su posterior edición.

##### 04. zona de edición

- Una vez finalizada la grabación, se habilitan los controles de edición para intervenir el nuevo audio.
- Seleccionar uno de los nueve efectos disponibles, distribuidos en tres secciones.
- Girar la perilla asociada a la sección correspondiente para modificar el parámetro del efecto y escuchar la transformación del sonido.
- Repetir el procedimiento con otros efectos para acumular progresivamente modificaciones sobre el audio.
- Ajustar el volumen específico del audio grabado mediante el control correspondiente.
- Una vez finalizada la edición, presionar el botón GUARDAR para almacenar el audio intervenido.
- El dispositivo incorpora el audio modificado junto con los audios anteriores, dejándolo disponible para su reproducción.

#### Pantalla 

##### **1. zona de reproducción**

La pantalla presenta una visualización de píxeles luminosos que se van iluminando progresivamente a medida que se guardan nuevos audios, representando visualmente la acumulación de registros.

En la parte superior se visualiza un contador numérico con la cantidad de audios guardados y la memoria disponible del dispositivo.

##### **2. zona de grabación**

Al iniciar la grabación, la pantalla muestra una cuenta regresiva de 10 a 0 segundos. En la parte superior, una barra de progreso disminuye progresivamente para indicar el tiempo restante de captura.

Al finalizar la grabación, la pantalla vuelve a mostrar la visualización general de los audios acumulados.

##### **3. zona de edición**

Durante la edición, la pantalla mantiene visible la visualización de los píxeles correspondientes a los audios almacenados.

Una vez finalizada la intervención y presionado el botón *guardar*, se incorpora una nueva agrupación de píxeles a la visualización general, actualizando el contador de audios acumulados.

![](./imagenes/pantalla.png)

#### Audio 

1. **Duración total**: el dispositivo cuenta con un ciclo de reproducción de 10 minutos, dividido en 60 segmentos de 10 segundos cada uno.

2. **Ingreso del audio**: cada nuevo audio grabado tiene una duración de 10 segundos.

3. **Distribución aleatoria**: al guardar un audio, el sistema le asigna aleatoriamente uno de los 60 segmentos disponibles. Esta distribución permite generar espacios vacíos entre los registros.

4. **Superposición**: si un segmento ya contiene uno o más audios, el nuevo registro puede incorporarse al mismo espacio, reproduciéndose simultáneamente con los anteriores.

5. **Espacios vacíos**: los segmentos que no contienen audios permanecen en silencio, generando pausas dentro de la composición sonora.

6. **Reproducción**: el dispositivo recorre los 60 segmentos durante los 10 minutos, reproduciendo los audios según su distribución y respetando los espacios de silencio.

7. **Loop**: al finalizar los 10 minutos, el ciclo vuelve a comenzar, conservando la distribución aleatoria de los audios almacenados.

![](./imagenes/audio.png)
   
#### Luces 

1. **Distribución:** el dispositivo cuenta con nueve luces LED, distribuidas en tres secciones de tres luces cada una. Cada luz corresponde a uno de los nueve efectos disponibles y está asociada a un botón.

2. **Estado inicial:** al encender el dispositivo, las nueve luces permanecen apagadas.

3. **Activación de la zona:** al finalizar la grabación, las nueve luces se encienden progresivamente, aumentan su brillo y luego se apagan, indicando que la zona de edición está disponible.

4. **Selección del efecto:** al presionar uno de los nueve botones, se activa la luz correspondiente y comienza a parpadear.

5. **Modificación del efecto:** mientras la luz parpadea, se modifica el sonido mediante la perilla asociada a la sección.

6. **Confirmación:** al presionar nuevamente el botón del efecto, la luz deja de parpadear y permanece encendida, indicando que la modificación fue aplicada.

7. **Selección de otro efecto:** al seleccionar otro botón, su luz comienza a parpadear, mientras las luces de los efectos anteriores permanecen encendidas de forma fija.

8. **Finalización:** al terminar la edición, las luces encendidas permiten identificar los efectos que fueron aplicados al audio.

![](./imagenes/luces.png)
   
<br>

#### Modificadores de sonido

| Categoría | Efecto | Descripción original | Descripción simplificada | Descripción coloquial |
| :--- | :--- | :--- | :--- | :--- |
| Envolventes | Attack | regula en cuánto tiempo tarda el sonido en llegar a su volumen máximo desde que empieza, le importa cuándo y cómo inicia, no importa cómo termina. | tiempo que demora el sonido en aparecer desde el silencio hasta su punto máximo. | si el sonido entra de golpe o despacio. |
| Envolventes | Release | regula en cuánto tiempo tarda el sonido en apagarse por completo desde que dejas de tocarlo, le importa cuándo y cómo termina, no cómo empezó. | tiempo que demora el sonido en desaparecer al soltarlo. | si el sonido se corta en seco o se va apagando de a poco. |
| FX / Modulación | Pitching | modifica la altura tonal del sonido para hacerlo más agudo o más grave sin cambiar necesariamente su duración, alterando directamente la afinación de la señal. | sube o baja qué tan agudo o grave suena el audio. | dejar el sonido más finito o más grueso. |
| FX / Modulación | Reverb | agrega rebotes y cola al sonido simulando las dimensiones de un espacio físico, cambiando la sensación de amplitud y distancia alrededor del audio. | simula el tamaño y el rebote del lugar donde suena el audio. | hacer que suene seco o con eco de un lugar grande. |
| FX / Modulación | Trémolo | hace que el volumen suba y baje de manera repetitiva siguiendo un ritmo constante, manteniendo el tono intacto mientras oscila solo su intensidad. | oscilación rápida y repetitiva del volumen. | hacer que el volumen suba y baje rápido todo el rato. |
| FX / Modulación | Bit crushing | reduce la resolución y la calidad digital del sonido, perdiendo detalles limpios para generar una textura áspera, granulada y sucia. | baja la calidad del audio hasta volverlo áspero y pixelado. | queda el sonido roto, sucio y con poca calidad. |
| FX / Modulación | Ring modulator | multiplica el sonido original por otra onda interna creando frecuencias nuevas y disonantes, haciendo que pierda su forma natural y tome un carácter metálico. | cruza el audio con otra señal para volverlo metálico y disonante. | vuelve el sonido metálico, robótico o raro. |
| FX / Modulación | Velocidad | controla qué tan rápido o lento se reproduce el audio en el tiempo, lo que al cambiar el ritmo también suele alterar qué tan agudo o grave se escucha. Al medio se puede escuchar a velocidad normal, luego dependiendo si el valor es mayor irá más rápido y si es menor irá más lento | acelera o frena el tiempo de reproducción del audio. | poner el audio más rápido o más lento. |
| Niveles / Ganancia | Volumen de audio | regula la intensidad de un sonido o pista individual antes de juntarse con el resto, y luego se integrará con ese nivel de volumen a la mezcla de sonidos | controla qué tan fuerte suena una sola pista. | subirle o bajarle el volumen a un solo sonido sin tocar el resto. |
| Niveles / Ganancia | Volumen general | regula la intensidad de salida de toda la mezcla, controlando el nivel final que escuchas al sumar todos los sonidos y efectos. | controla la fuerza final de todo el conjunto a la vez. | sube o baja el volumen general |

### Diagramas

![](./imagenes/dis8645-2026-2-esq.png)

![](./imagenes/dis8645-2026-2.png)

### Proceso

|   |   |   |   |
| --- | --- | --- | --- |
| <img src="./imagenes/drive/00.jpg" alt="00" width="100%"> | <img src="./imagenes/drive/01.jpg" alt="01" width="100%"> | <img src="./imagenes/drive/02.jpg" alt="02" width="100%"> | <img src="./imagenes/drive/03.jpg" alt="03" width="100%"> |
| <img src="./imagenes/drive/04.jpg" alt="04" width="100%"> | <img src="./imagenes/drive/05.jpg" alt="05" width="100%"> | <img src="./imagenes/drive/06.jpg" alt="06" width="100%"> | <img src="./imagenes/drive/07.jpg" alt="07" width="100%"> |
| <img src="./imagenes/drive/08.jpg" alt="08" width="100%"> | <img src="./imagenes/drive/09.jpg" alt="09" width="100%"> | <img src="./imagenes/drive/10.jpg" alt="10" width="100%"> | <img src="./imagenes/drive/11.jpg" alt="11" width="100%"> |
| <img src="./imagenes/drive/12.jpg" alt="12" width="100%"> | <img src="./imagenes/drive/13.jpg" alt="13" width="100%"> | <img src="./imagenes/drive/14.jpg" alt="14" width="100%"> | <img src="./imagenes/drive/15.jpg" alt="15" width="100%"> |
| <img src="./imagenes/drive/16.jpg" alt="16" width="100%"> | <img src="./imagenes/drive/17.jpg" alt="17" width="100%"> | <img src="./imagenes/drive/18.jpg" alt="18" width="100%"> | <img src="./imagenes/drive/19.jpg" alt="19" width="100%"> |
| <img src="./imagenes/drive/20.jpg" alt="20" width="100%"> | <img src="./imagenes/drive/21.jpg" alt="21" width="100%"> | <img src="./imagenes/drive/22.jpg" alt="22" width="100%"> | <img src="./imagenes/drive/23.jpg" alt="23" width="100%"> |
| <img src="./imagenes/drive/24.jpg" alt="24" width="100%"> | <img src="./imagenes/drive/25.jpg" alt="25" width="100%"> | <img src="./imagenes/drive/26.jpg" alt="26" width="100%"> | <img src="./imagenes/drive/27.jpg" alt="27" width="100%"> |
| <img src="./imagenes/drive/28.jpg" alt="28" width="100%"> | <img src="./imagenes/drive/29.jpg" alt="29" width="100%"> | <img src="./imagenes/drive/30.jpg" alt="30" width="100%"> | <img src="./imagenes/drive/31.jpg" alt="31" width="100%"> |
| <img src="./imagenes/drive/32.jpg" alt="32" width="100%"> | <img src="./imagenes/drive/33.jpg" alt="33" width="100%"> | <img src="./imagenes/drive/34.jpg" alt="34" width="100%"> | <img src="./imagenes/drive/35.jpg" alt="35" width="100%"> |
| <img src="./imagenes/drive/36.jpg" alt="36" width="100%"> | <img src="./imagenes/drive/37.jpg" alt="37" width="100%"> |   |   |


### BOM

| # | Item | Cant. | Valor | Link | Imagen |
| - | -------------------- | ----- | ------- | ---- | ------ |
| 1 | Raspberry Pi Pico 2W | 01 | $14.990 | <https://mcielectronics.cl/shop/product/raspberry-pi-pico-2-w-con-headers/> | <img src="./imagenes/pi-pico-2w.png" alt="" width="100%"> |
| 2 | Micrófono I2S INMP441 | 01 | $5.890<sup><b>1</b> | <https://www.mechatronicstore.cl/modulo-microfono-i2s-inmp441/> | <img src="./imagenes/microfono.jpg" alt="" width="100%"> |
| 3 | PCM5102A decodificador DAC | 01 | $1.122<sup><b>2</b> | <https://es.aliexpress.com/item/1005006104038963.html> | ![](./imagenes/pcm.avif) |
| 4 | Módulo PAM8302 | 01 | $720<sup><b>2</b> | https://es.aliexpress.com/item/1005007274382818.html | ![](./imagenes/amp.avif) |
| 5 | Pantalla LCD Oled Azul y Amarillo 0,96 | 01 | $4.500 | https://afel.cl/products/pantalla-lcd-oled-azul-y-amarillo-0-96 | ![](./imagenes/pantalla.jpg)
| 6 | Módulo Multiplexor CD74HC4067 | 02 | $2.000 | https://afel.cl/products/modulo-multiplexor-cd74hc4067 | ![](./imagenes/multi.webp) |
| 7 | Botones | 12 | $1.500 | https://afel.cl/products/kit-boton-tactil-6x6x5-interruptor-5-unidades | ![](./imagenes/botones.png) |
| 8 | Potenciometros | 2 | $2.330 | https://es.aliexpress.com/item/1005009244496972.html | ![](./imagenes/potenciometro.png) |
| 9 | Luces led | 9 | $1.138 |https://es.aliexpress.com/item/1005003144912658.html | ![](./imagenes/led.png) |
| 10 | Slider | 3 | $1.973 | https://es.aliexpress.com/item/1005010380785910.html | ![](./imagenes/slider.png) |
| 11 | 74HC595 | 2 | $4.000 | https://afel.cl/products/pack-5-chips-74hc595-shift-registers | ![](./imagenes/registro.png) |
| 12 | 74HC4051 | 1 | $2.300 | https://www.mechatronicstore.cl/multiplexor-analogico-cjmcu-4051-8-canales/ | ![](./imagenes/multiplexor2.png) |
| 13 | Lector SD Card | 1 | $1.000 | https://afel.cl/products/modulo-lector-tarjetas-sd | ![](./imagenes/lector.png) |
| 14 | Parlante | 1 | $3.000 | https://afel.cl/products/mini-parlante-altavoz-de-3w | ![](./imagenes/parlante.png) |
| 15 | PCB perforada | 4 | $3.153 | https://es.aliexpress.com/item/1005012773468288.html| ![](./imagenes/pcb.png) |
| 16 | Pin Header 1 x20 | 2 | $500 | https://afel.cl/products/regleta-macho-hembra-pin-header | ![](./imagenes/header.png) |

### pseudo - código

- Se establece que:
  - `sonido` es una grabación sin ninguna modificación. Es nuestro pez
  -  Al editar sus parámetros la entendemos como `audio`. Ahora nuestro pez es un pescado
  - Una vez que se guarda, se añade a los demás `audios` y forma un `conjuntoDeAudios`. Este es nuetro pescado cocinado, no se puede "_**des**cocinar_"
  -Todos los `audios` guardados se reproducen en nuestro `canvas`, es decir, nuestro lienzo que podemos reproducir en cualquier momento pero no editar. El equivalente a decir el tamño del plato

- Ahora se inicia la máquina con el `interruptorGeneral`, cuando esta apagada queda en estado suspensión y se bloquean todas las funciones

```cpp

bool interruptorGeneral; // valor asociado a la lectura del switch o botón 
bool funcionamientoMaquina; // depende del interruptorGeneral
// si es true la maquina realiza sus funciones con normalidad
// si es false, la maquina debe tener un led encendido que indica que recibe corriente

if (interruptorGeneral){
funcionamientoMaquina = 1;}

```

- Se consulta si hay `conjuntoDeAudios`

- En caso de haber se habilitan 2 modos y estos corresponden a `reproduccion` y `grabacion`

    - `reproduccion` permite escuchar el `conjuntoDeAudios`

        - Al activar esta opción, se inhabilta el modo grabar mientras dure la reproducción (los bótones dejar de ser leidos)

        - Posee 1 boton de `reproducción`, que si se presiona una vez inicia el proceso y para cancelarlo se presiona nuevamente para `detener`

        - La reproducción de `audios` es siempre en bucle
        
    - `grabacion` permite guardar sonidos de hasta un máximo de 30 segundos

        - Para grabar se presiona el boton asociado

        - para detener la grabacion antes de los 30s se vuelve a presionar el botón. Esto inicia automáticamente el modo de `edición`

        - Mientras esto ocurre se bloquea cualquier otro modo e inica la reproducción en bucle del sonido hasta que se guarde

        - Además los leds asociados a los efectos prenden por un corto periodo de tiempo, de manera que indican que esta sección se habilitó

        - Estos efectos de sonido se dividen en 3 secciones con 3 modificadores cada una

        - Cada sección posee su potenciómetro deslizable que modifica los valores asociados

        - Al seleccionar un efecto se mantiene oscilando el led

        - Para terminar con el efecto y guardar sus cambios se presiona el botón asociado o se selecciona otro efecto

        - Al terminar de editar se guarda el `audio` con su botón asignado y se deja de reproducir en bucle

        - Una vez guardado el `audio` se le asigna una posición "aleatoria" en la que va a sonar en el `conjuntoDeAudios`

- En caso de no haber `conjuntoDeAudios` se bloquean todas las funciones a exepción de `grabar`, la cual al iniciarse ocurre con normalidad tal como se describio anteriormente

- Si la máquina es apagada desde el `interruptorGeneral`, el `conjuntoDeAudios` debe quedar almancenado

#### Conexiones

[Esquematico alpha](./esquematicos/v01/sin-nombre/sin-nombre.pdf)

| class | Lugar      | Nombre |   |
| ----- | ---------- | ------ | - |
| Boton | CD74HP4067 C0  | `fxAttack` | - |
| Boton | CD74HP4067 C1  | `fxRelease` | - |
| Boton | CD74HP4067 C2  | `fxHighPassF` | - |
| Boton | CD74HP4067 C3  | `fxPitching` | - |
| Boton | CD74HP4067 C4  | `fxReverb` | - |
| Boton | CD74HP4067 C5  | `fxTremolo` | - |
| Boton | CD74HP4067 C6  | `fxBitCrushing` | - |
| Boton | CD74HP4067 C7  | `fxRingModulator` | - |
| Boton | CD74HP4067 C8  | `fxVelocidad` | - |
| Boton | CD74HP4067 C9  | `guardarEdicion` | - |
| Boton | CD74HP4067 C10 | `botonGrabar` | - |
| Boton | CD74HP4067 C11 | `botonReproducir` | - |
| Boton | CD74HP4067 C12 | `SwitchEncendido` | - |
| MultiplexorCD74HP4067 | GPIO 14 | `botonesS0` | - |
| MultiplexorCD74HP4067 | GPIO 15 | `botonesS1` | - |
| MultiplexorCD74HP4067 | GPIO 10 | `botonesS2` | - |
| MultiplexorCD74HP4067 | GPIO 17 | `botonesS3` | - |
| MultiplexorCD74HP4067 | GPIO 18 | `botonesSignal` | - |
| MultiplexorCD74HP4067 | GND | `botonesEnable` | - |
| Lucecita | 74HC595 Q0  | `fxAttack` | - |
| Lucecita | 74HC595 Q1  | `fxRelease` | - |
| Lucecita | 74HC595 Q2  | `fxHighPassF` | - |
| Lucecita | 74HC595 Q3  | `fxPitching` | - |
| Lucecita | 74HC595 Q4  | `fxReverb` | - |
| Lucecita | 74HC595 Q5  | `fxTremolo` | - |
| Lucecita | 74HC595 Q6  | `fxBitCrushing` | - |
| Lucecita | 74HC595 Q7  | `fxRingModulator` | - |
| Lucecita | 74HC595 2do Q0  | `fxVelocidad` | - |
| Multiplexor74HC595 | GPIO 8 | `lucecitasSCHP` | - |
| Multiplexor74HC595 | GPIO 7 | `lucecitasSTCP` | - |
| Multiplexor74HC595 | GPIO 6 | `lucecitasDS` | - |
| Perilla | 74HC4051 Q0 | `volumenGeneral` | - |
| Perilla | 74HC4051 Q1 | `volumenEspecifico` | - |
| Perilla | 74HC4051 Q2  | `fx6al8` | - |
| Perilla | 74HC4051 Q3 | `fx3al5` | - |
| Perilla | 74HC4051 Q4 | `fx0al2` | - |
| Multiplexor74HC4051 | GPIO 26 | `perillaSignal` | - |
| Multiplexor74HC4051 | GPIO 13 | `perillaS0` | - |
| Multiplexor74HC4051 | GPIO 12 | `perillaS1` | - |
| Multiplexor74HC4051 | GPIO 11 | `perillaS2` | - |
| Pantalla | GPIO 4 | `pantallaSDA` | - |
| Pantalla | GPIO 5 | `pantallaSCL` | - |
| SDModulo | GPIO 9 | `sdCS` | - |
| SDModulo | GPIO 3 | `sdDI` | - |
| SDModulo | GPIO 2 | `sdCLK` | - |
| SDModulo | GPIO 16 | `sdDO` | - |
| INMP441 |  GPIO 19 | `micSD` | - |
| INMP441 | GPIO 28 | `micWS` | - |
| INMP441 | GPIO 27 | `micCLK` | - |
| INMP441 | GND | `micLR` | - |
| PCM5102A | GPIO20 | `ampliDIN` | - | 
| PCM5102A |GPIO 21 | `ampliBCK` | - |
| PCM5102A | GND | `ampliSCK` | - |

#### Modo Reproducir

Encargado de la reproducción del `conjuntoDeAudios`, utiliza 2 botones y posee una pantalla para visualizar desde la cantidad de audios que existen dentro del conjunto hasta la frecuencia con la que pueden ingresar cada audio. Los 2 botones son para la reproducción del conjunto y para detener la reproducción.

El elemento de la pantalla muestra [...]

`botonReproducir` es la instancia de la clase BotonGrupo1 y consiste de un push button, este lee y detecta cuando es presionado el botón, ignora doble click, cuanto tiempo se presiona (sin contar el _debounce_), una vez que inicia se debe utilizar `botonDetener`para detener el bucle

`botonDetener` es la instancia que detiene y cancela la reproducción

> revisar que tan necesario son 2 botones que hagan esto, ver que sea solo uno o un switch

#### Modo Grabar

Inicia presionando `botonGrabar`, el que solo detecta presionados y cambio de estados, es decir que se presiona una vez para iniciar y una segunda vez para cortar la grabación antes de 10 segundos (este corresponde al límite de duración que posee la grabación), posee un pequeño tiempo para que no se presione 2 veces y queden grabados de menos de 0.5s.

Una vez que se detiene la grabación con el segundo _click_ automáticamente se inicia la edición del sonido grabado

Se establece que el limite de audios guardados es 200

En este modo quedan bloqueados cualquier otra interacción que no sea grabar, además que si se presiona grabar durante la reproducción, se detiene está y se inicia el modo grabar. 

##### Modo Editar

Al entrar a esta sección el sonido grabado se reproduce en bucle para notar como los efectos interfieren en tiempo real, además el brillo de los leds subirá y disminuira una sola vez al inicio por 1.5s para indicar que es esta la sección en la que se debe trabajar. Para seleccionar alguno de estos efectos se seleccionará cualquier botón asociado, su led se encenderá y se bloquearan todos las opciones fuera de este modo. 

Con el efecto deseado listo a editar se cambiará el valor del potenciómetro deslizable y se oíra su intervención en el sonido de manera inmediata, al seleccionar el mismo efecto u otro el valor del pote se guardará automáticamente y como respuesta visual se tendrá su led asociado encendido de manera constante

Una vez se hayan hecho los cambios deseados, se podrá presionar el botón de `guardarEdicion` lo que hace que el sónido editado ingrese a uno de los 60 puntos posibles en los que inicia a sonar con la mezcla / conjunto

Siempre que se cambie de efecto o se salga con el botón guardar efectos se deberá guardar el valor asociado al efecto que se estaba editando

Al reeditar un efecto, este ocurre con el valor actual de la slider

<br>

#### Estructura

Se considera ordenar el código en distintas clases, a continuación se listan algunas a considerar

- Boton (lectura de botones)

- Perilla (lectura de perillas)

- Multiplexor (pensado en un multiplexor para optimizar la lecutra de perillas)

- lucecita (describen el funcionamiento de los distintos estados)

- [NombreEfecto] (se encarga de la complejidad de como debe modificar el `audio`)

- Aleatoriedad (es una estructura que simula aleatoriadad necesaria para el funcionamiento de la máquina)

- Conversor (lógica detrás de la placa ---- que convierte audio digital a análogo)

- Amplificacion (lógica detrás de la placa ---- que convierte amplifica el sónido)

- Reproduccion (define al modo `reproduccion`)

- Grabar (define al modo `grabar`)

- Microfono (establece como se comunica el micrófono con el microcontrolador)

- SDCard (se encarga de la lógica detrás de la grabación y lectura de datos)

<br>

### Wokwi

### version_01

https://wokwi.com/projects/480724591872061441

En este primer acercamiento se buscó replicar la lógica detrás del guardado de audios en la memoria, es por ello que se utlizo el `Serial Monitor` para imprimir mensajes que dan a entender la cantidad de sonidos guardados y su duración, esta se observa según la cantidad de dígitos de cada número

### version_02

https://wokwi.com/projects/479151932434500609

En esta versión nos acercamos a la relación que existen entre los diversos leds y botones al momento de trabajar en la edición de interfaz, estos fueron los primeros acercamienos a ver una interfaz y como dialogar con el usuario

### version_03

https://wokwi.com/projects/481142445555191809

Finalmente tenemos una versión donde vemos conexiones y funcionamientos, por la imposibilidad de representar la lógica pensada para el sónido se utilizará el `Serial Monitor` para representar lo que ocurre en cada sección y proceso, es importante mencionar que se tuvieron que realizar algunos IC para poder representar funcionamientos, tales como el INMP441, que corresponde a un micrófono

![](./imagenes/image.png)

<br>

## Referentes

### Brian Eno

Brian Eno y Música Ambiental
Los experimentos de Brian Eno con loops de cinta se remontan hasta el álbum colaborativo de 1973 (No Pussyfooting), con Robert Fripp, guitarrista de King Crimson. Para la grabación de (No Pussyfooting), Eno empleó un experimento temprano de bucle de cinta sonido-a-sonido, en el que conectaba la guitarra de Robert Fripp a dos gravadoras que luego se reintroducían entre sí.

Las melodías de guitarra de Fripp se grababan y luego rebotaban entre las dos máquinas de cinta, creando largos y desvanecidos retardos que se acumulaban hasta crear un paisaje sonoro denso. La duración del retardo se controlaba por la distancia física entre las dos máquinas.

https://www.youtube.com/watch?v=BLISCdzW4y8

### The Disintegration Loops  William Basinski

The Disintegration Loops es una obra del compositor estadounidense William Basinski publicada a partir de 2002.

Basinski recuperó antiguas grabaciones musicales que había realizado en cintas magnéticas durante los años ochenta. Al intentar digitalizarlas en 2001, descubrió que las cintas se estaban deteriorando con cada reproducción: las partículas magnéticas se desprendían progresivamente, provocando pérdidas y alteraciones en el sonido.

### The Avalanches

El grupo recopila fragmentos de distintas fuentes sonoras: discos antiguos, voces, instrumentos, sonidos de animales y grabaciones ambientales. Luego selecciona pequeños fragmentos, los recorta, modifica y combina para construir nuevas composiciones.

En Since I Left You se utilizaron miles de samples, creando una especie de collage sonoro donde grabaciones de distintas épocas y procedencias se relacionan para formar una nueva pieza musical.

### [Kaleidoloop](https://forum.critterandguitari.com/t/kaleidoloop-returns/10321)

El Critter & Guitari Kaleidoloop es un sampler y looper portátil diseñado para grabar sonidos, crear bucles con estos y manipularlos en tiempo real. 

Esta fue otra de las máquinas que apenas la vimos nos abrió muchas respuestas como también muchas preguntas. Partiendo desde cómo podría interactuar el usuario con la interfaz, ya sea en el gesto de acercarse a grabar su voz, o incluso abriendo la discusión sobre si el usuario tiende a grabar solo presionando una vez el botón o manteniéndolo presionado.

La disposición de los componentes también nos dio a comprender ciertas importancias, por ejemplo que el micrófono esté extendido físicamente da a entender muy de inmediato que su función principal es grabar. Sin embargo, los botones al ser todos iguales y no tener ningún símbolo que los diferencie uno de otro (viéndolo desde frente) dejan una confusión al usuario al no comprender como se utilizan y tiende a buscar la respuesta en cómo se está reproduciendo el sonido, antes de ver el manual que contiene detrás por ejemplo. 

Otra cosa que rescatamos al estar utilizando este aparato, fue que nos importa mucho que el usuario tenga ambas opciones de reproducir lo que está escuchando desde el mismo objeto o conectarlo a otro dispositivo amplificador.

Además nosotras queremos representar visualmente cómo el sonido se va sumando hasta que ya no quede espacio para más audio. El Kaleidoloop muestra qué tan llena está la memoria a través de una lógica de un rango de 1 a 4 parpadeos de un led. Nosotras seguiremos este premisa de representar la capacidad de audios que se van almacenando, pero a través de una pantalla.

<br>

<img src="./imagenes/kaleidoloop.png" alt="" width="50%">

<br>

También desarmamos este aparato para ver el funcionamiento interno y nos dimos cuenta de que utiliza este chip. Algo que nos demuestra que existen otros tipos de controladores que son capaces de realizar cosas similares a las que estamos haciendo con la Raspi.

#### [Circuito Integrado LPC2138FBD64](https://www.y-ic.com/pdf/Freescale-NXP-Semiconductors/LPC2138FBD64.html)

<img src="./imagenes/lpc2138fbd64.jpg" alt="" width="20%">

### [MOOG GRANDMOTHER](https://www.moogmusic.com/synthesizers/grandmother/)

<br>

El Grandmother de Moog, pertenece a una familia de sintetizadores analógicos semimodulares, que quiere decir que tiene 41 puntos de conexión para conectar con otros módulos de sonido, pero que también se puede usar individualmente sin conectar cables.
Este es uno de nuestros principales referentes porque desde aquí pudimos interactuar de manera tangible para comprender como se modula el sonido a través de los efectos que se aplican a las ondas propias de los osciladores del sintetizador.

Por otra parte, hay varias cosas que al momento de estar utilizando este dispositivo nos hicieron ruido respecto a la accesibilidad y organización de la interfaz, por ejemplo, el hecho de que nos costó demasiado encontrar el volumen general, el cuál estaba en un lugar con poca jerarquía visual y pasaba muy desapercibido al estar contiguo al efecto de reverb y, si bien estaba en la sección de output, habían perillas que parecían ser más importantes que esta.

<img src="./imagenes/grandmother.jpg" alt="" width="50%">

### [Mini Glitch](https://electricmojoguitars.com/products/tkog-mini-glitch)

<br>

Es un pedal que crea un glitch aleatorio en el sonido y sirve también para hacer looping experimental. Funciona capturando una muestra corta de señal y luego la repite, en otras palabras graba por sobre sí mismo y se realiza un feedback. Lo que rescatamos de este pedal es el funcionamiento que tiene: el bucle, el efecto de glitch y por sobre todo que use su propia señal para repetir es una lógica que nuestro proyecto busca al introducir audios sobre otros.

<img src="./imagenes/mini-glitch.png" alt="" width="50%">

<br>

### [NYQUIST - Bit Crush](https://notpedals.com/products/nyquist)

<br>

Este es un pedal de efectos hechos con componentes analógicos. El efecto que produce es como el de pixelar el sonido, haciendo que este pierda nitidez. Nosotras rescatamos el efecto como tal y lo integramos a nuestra sección de edición de audio.

### [OP-1 field](https://teenage.engineering/products/op-1)

<br>

El OP-1 field de Teenage Engineering es un sintetizador, sampler y caja de ritmos portátil que trabaja con la lógica de una grabadora de cinta de 4 pistas. Además, trae micrófono y parlante integrados, por lo que se puede grabar, intervenir y escuchar sin conectar nada más.

Lo que rescatamos de este dispositivo es la grabación por capas, en la que cada nueva toma se suma a las anteriores en la cinta. Es muy parecido a como queremos que los audios se acumulen en nuestro `conjuntoDeAudios`. También nos interesó cómo su pantalla muestra de forma gráfica lo que está pasando con el sonido. A eso se suma que cada perilla tiene un color que se repite en la pantalla, lo que hace evidente qué parámetro se está modificando. Esto nos sirvió para pensar la relación entre nuestros sliders, los LEDs de cada efecto y la visualización de los audios acumulados.

<img src="./imagenes/op-1.png" alt="" width="50%">

<br>

<img src="./imagenes/bit-crusher.webp" alt="" width="50%">

<br>

### [Iam Noise](https://www.instagram.com/i.am_noise/)

Cuenta de instagram dedicada a realizar disitintas intervenciones a cassette, mediante las cuales explora el concepto de ruido, algo fundamental para nuestro trabajo, sumado a la experimentación de distintos formatos

[![](./imagenes/sc26.png)](https://www.instagram.com/p/DfIXCBJxZp6/)

Video que recomendamos

### Mr tape (Modris Skaistkalns)

El trabajo como dj de Modris Skaistkalns se basó en adaptar magnetófonos soviéticos de bobina abierta para mezclar, cortar y hacer scratch como si fueran tornamesas. Esto fue debiddo a su contexto, ya que en Letonia conseeguir vinilos occidentales era bastante complejo por el frío clima político (guerra fría). Esto nos habla de como con menos se puede hacer más y que la innovación viene acompañada de limitaciones

https://www.youtube.com/watch?v=7Xuy0GAsnNQ

## Comentarios Claude

### v01

Revisión de inconsistencias entre las secciones del README y el `diagram.json` de `codigos/proyecto-03-v02`, hecha antes de escribir el `main.cpp` para Wokwi (Raspberry Pi Pico SDK). En el código, la grabación y la reproducción de audio se reemplazan por mensajes en el Serial Monitor.

El `diagram.json` actual coincide con la tabla de **Conexiones**: el switch de encendido va al C12 del CD74HC4067 y el INMP441 está en GPIO 19, 28 y 27. Las inconsistencias que siguen están dentro del propio README.

#### Decisiones ya tomadas

| # | Tema | Inconsistencia en el README | Decisión |
| - | ---- | --------------------------- | -------- |
| 1 | Duración de la grabación | "Sobre el proyecto" dice 30 s; la interfaz, la coreografía y el pseudocódigo dicen 10 s. | Máximo de 30 s. Se puede cortar antes con una segunda pulsación, siempre que hayan pasado al menos 0,5 s. |
| 2 | Botón de reproducción | La interfaz y la coreografía dicen reproducir/pausar. "Sobre el proyecto" dice que no hay pausa. El pseudocódigo y el Modo Reproducir usan dos botones (`botonReproducir` y `botonDetener`), pero en las conexiones solo existe `botonReproducir` (C11). | Un solo botón que alterna: reproduce desde el segundo 0 en bucle y detiene volviendo al inicio. No hay pausa. |
| 3 | Llenado de la mezcla | "Sobre el proyecto" dice que al ocupar los 60 puntos ya no se puede grabar; la sección Audio permite superponer varios audios en un mismo segmento. | El segmento se asigna al azar entre los 60, con superposición. El límite son **120 audios**; al llegar a 120 se bloquea la grabación. Este límite no aparece en el README. |
| 4 | LEDs al seleccionar un efecto | La sección Luces dice que los efectos ya aplicados quedan encendidos fijos; el pseudocódigo dice que los demás se apagan. | Los aplicados quedan fijos, el seleccionado parpadea y un efecto aplicado se puede volver a seleccionar para reeditarlo. |
| 5 | Tarjeta SD | Se usa para almacenar el `conjuntoDeAudios`, pero el Pico SDK de Wokwi no incluye una librería FAT. | No se usa. El conjunto vive en RAM y el guardado se informa por serial. |
| 6 | DAC y amplificador | PCM5102A y PAM8302. | No se controlan sus pines. Todo lo que sonaría se informa por serial. |
| 7 | Pantalla | — | Se implementa lo descrito en la sección Pantalla: presentación al encender, contador de audios, grilla de 60 segmentos y cuenta regresiva con barra durante la grabación. |

#### Ambigüedades pendientes

Estas afectan directamente el código:

1. **Efectos que no calzan.** La tabla de *Modificadores de sonido* tiene 8 efectos más 2 volúmenes y no incluye High-pass. Las *Conexiones* tienen 9 botones de efecto e incluyen `fxHighPassF`, que no se describe en ningún lado.
2. **Agrupación de los efectos.** La tabla agrupa en Envolventes (2), FX/Modulación (6) y Niveles (2). Las conexiones agrupan de a 3 por slider: `fx0al2` (Attack, Release, HighPass), `fx3al5` (Pitching, Reverb, Trémolo) y `fx6al8` (BitCrushing, RingModulator, Velocidad).
3. **LEDs que no existen en el hardware.** El pseudocódigo pide un LED que indique que la máquina recibe corriente y 2 LEDs indicadores de modo (reproducción y grabación). No están en el BOM, en las conexiones ni en el diagrama.
4. **Animación al entrar a edición.** Hay tres versiones:
   - *Luces*: "se encienden progresivamente, aumentan su brillo y luego se apagan".
   - *Modo Editar*: el brillo sube y baja una sola vez durante 1,5 s.
   - *Pseudocódigo*: "empiezan a variar su brillo mediante PWM", sin decir que termine.

   Además, los LEDs van por 74HC595, que no tiene PWM, así que el brillo habría que simularlo por software.
5. **Textos de la pantalla.**
   - No se dice cuál es "el nombre del proyecto" que aparece al encender.
   - "Memoria disponible" no tiene unidad (¿audios restantes de 120? ¿porcentaje?).
   - En *Modo Reproducir*, "El elemento de la pantalla muestra [...]" quedó incompleto.
   - "La frecuencia con la que pueden ingresar cada audio" no se entiende.
   - No se dice si la pantalla muestra algo distinto mientras se reproduce la mezcla.
6. **Reproducir y grabar a la vez.** El pseudocódigo bloquea la grabación mientras se reproduce la mezcla, pero no se dice qué pasa con la mezcla durante la grabación y la edición: ¿se bloquea el botón de reproducir o se detiene la mezcla?
7. **Apagar sin guardar.** No se dice qué pasa con un sonido que se está grabando o editando sin guardar si se apaga la máquina: ¿se descarta, se guarda solo o se bloquea el apagado?
8. **Guardar con un efecto parpadeando.** No se dice si ese efecto se aplica con el valor actual del slider o se descarta.
9. **Valor inicial al reeditar.** No se dice si un efecto reeditado parte del valor que tenía guardado o de la posición actual del slider.
10. **Volumen específico.** No se dice si se puede ajustar en cualquier momento de la edición o solo de una forma particular, ni si se guarda junto al audio.

Estas no cambian el código, pero conviene corregirlas en el README:

11. **Nombres que no coinciden.**
    - `guardadEfectos` (C9) en las conexiones, `guardarEdicion` en Modo Editar y "Botón guardar" en la interfaz.
    - `interruptorGeneral`, `interruptorEncendido` y `botonEncendido`. Además está listado como clase `Boton`, pero en el diagrama es un slide switch.
    - `Lucesita` / `Lucecita`.
    - HP4067 / CD74HC4067.
12. **"74HC595 Q8" no existe.** El 74HC595 tiene Q0 a Q7. `fxVelocidad` está en el Q0 del segundo 74HC595, encadenado desde el Q7S del primero.
13. **Conexiones incompletas.** La tabla no incluye el LCK del PCM5102A, que en el diagrama va a GPIO 22. El PAM8302 no aparece en la tabla.
14. **Cantidad de multiplexores.** El BOM indica 2 CD74HC4067, pero se usa uno solo (más un 74HC4051 para las perillas).
15. **Placa distinta.** El README habla de una Raspberry Pi Pico 2 W y el diagrama de Wokwi usa `wokwi-pi-pico`, que es la Pico 1 (RP2040).
16. **Modo Borrar.** La sección *Estructura* lista una clase `Borrar`, pero "Sobre el proyecto" dice que no se puede borrar.
17. **Persistencia al apagar.** Se pide que el `conjuntoDeAudios` quede almacenado al apagar. Sin la SD, en Wokwi solo se conserva en RAM mientras dure la simulación.
18. **Doble click en reproducir.** En *Modo Reproducir*, `botonReproducir` "ignora doble click, cuanto tiempo se presiona", y no queda claro qué comportamiento se busca.
19. **Pausa en la interfaz.** La tabla de interfaz y la coreografía todavía dicen "reproducción / pausa", lo que contradice la decisión 2.

### v02

`codigos/proyecto-03-v02/main.cpp` ya está escrito y compila sin errores ni advertencias con el Pico SDK 2.3.1. No se ha probado en Wokwi. Usa `pico_stdlib`, `hardware_adc` y `hardware_i2c`.

#### Decisiones nuevas

| # | Tema | Decisión |
| - | ---- | -------- |
| 1 | Duración de la grabación | Máximo de 30 s. La cuenta regresiva de la pantalla va de 30 a 0. Un audio puede seguir sonando en los 2 segmentos siguientes. |
| 2 | Límite de audios | 200, como dice *Modo Grabar* (reemplaza el 120 de la tabla de v01). |
| 3 | Animación al entrar a edición | Los 9 LEDs se encienden fijos un momento y se apagan, sin PWM. |
| 4 | Apagar sin guardar | El sonido que se estaba grabando o editando se descarta. El `conjuntoDeAudios` se conserva en RAM. |
| 5 | Presentación | "grupo-01" durante 2 s. |
| 6 | Memoria disponible | Porcentaje libre respecto de los 200 audios. |
| 7 | Pantalla durante la reproducción | La vista general, con un marco en el segmento que está sonando. |
| 8 | Volumen específico | Se mueve libremente durante la edición y su valor se guarda junto al audio. |
| 9 | Audios que se pasan del ciclo | Lo que sobra después de 10:00 suena al inicio de la vuelta siguiente. |
| 10 | Velocidad | De 45 a 55 es velocidad normal (1x). Bajo 45 va más lento, hasta 0,5x en 0; sobre 55 va más rápido, hasta 2x en 100. El serial muestra el valor, el texto (normal, más lento o más rápido) y el factor. |
| 11 | Grabar durante la reproducción | Mientras se reproduce la mezcla se puede presionar grabar. La mezcla se detiene y vuelve al inicio, y empieza la grabación. Después de guardar, la máquina queda en el modo general sin reproducir. |

#### Valores elegidos sin especificación (revisar)

Estos valores no están definidos en el README. Son constantes al inicio de `main.cpp` y se pueden cambiar:

- **Duración de la animación de entrada a edición:** 1,5 s, tomados de *Modo Editar*.
- **Parpadeo del efecto en edición:** 250 ms encendido y 250 ms apagado.
- **Anti-rebote de los botones:** 30 ms.
- **Al apagar, la pantalla se apaga.** El README solo dice que "se bloquean todas las funciones".
- **Al volver a encender, se muestra de nuevo la presentación de 2 s.**
- **Grilla de la pantalla:** 12 × 5 segmentos. Cada audio suma un bloque de 2×2 píxeles, con un máximo visible de 12 por segmento; desde el audio 13 de un mismo segmento la celda ya no cambia. Un segmento vacío se ve como un punto.
- **Primera vuelta de la mezcla:** lo que sobra de los audios de los últimos segmentos no suena al inicio, porque antes no había sonado nada.
- **El volumen general se informa por serial cada vez que cambia**, en cualquier modo mientras la máquina está encendida.
- **El switch de encendido (C12) en HIGH significa encendido.**
- **Aleatoriedad:** un *xorshift* cuya semilla se mezcla con el momento exacto en que se presiona cada botón.

#### Inconsistencias que siguen en el README

1. La interfaz ("Botón GRABAR: durante 10 segundos"), la coreografía (cuenta regresiva de 10 segundos), *Pantalla* (cuenta regresiva de 10 a 0) y *Audio* ("cada nuevo audio grabado tiene una duración de 10 segundos") todavía dicen 10 s.
2. *Sobre el proyecto* todavía dice que al ocupar los 60 puntos ya no se puede grabar, y no menciona el límite de 200.
3. *Luces* (punto 3) y *Modo Editar* todavía describen el brillo subiendo y bajando, en vez de encenderse fijo y apagarse.
4. La decisión 3 de la tabla de v01 todavía dice 120 audios.
5. `fxHighPassF` sigue sin descripción en la tabla de *Modificadores de sonido*.
6. En la interfaz, la zona de edición dice "3 perillas", pero son sliders.
7. En la tabla de conexiones dice `CD74HP4067`; el nombre del integrado es CD74HC4067.
8. El pseudocódigo todavía dice que al reproducir "se inhabilita el modo grabar mientras dure la reproducción", lo que contradice la decisión 11.

### v03 — revisión de factibilidad

Revisión de si el dispositivo descrito en el README se puede construir con el BOM actual y en el tiempo que queda. Se basa en el README, en el firmware más avanzado en hardware real (`codigos/50n1d0-v08`, con la variante con SD en `codigos/proyecto-03-v01`), en la simulación lógica (`codigos/proyecto-03-v02`) y en el script `convertir-raw`.

#### Veredicto

**Es factible, con ajustes.** La interfaz (botones, LEDs, sliders, pantalla) y la reproducción con efectos ya están resueltas o tienen poco riesgo. Lo que todavía no existe y concentra el riesgo es la **cadena de audio completa**: grabar con el micrófono, guardar en la SD, aplicar los efectos sobre lo grabado y reproducir la mezcla acumulada. Ninguna versión del código graba sonido todavía.

#### Estado actual

| Parte | Estado | Dónde |
| ----- | ------ | ----- |
| Lógica de modos, LEDs, botones, pantalla | Simulada, solo con mensajes en el Serial Monitor | `proyecto-03-v02` (Wokwi) |
| Salida de audio I2S con volumen | Funciona en hardware | `50n1d0-v08` (`Ampli`) |
| Velocidad (0,5x a 2x con interpolación) | Funciona en hardware | `50n1d0-v08` (`Velocidad`) |
| Filtro pasa bajos / pasa altos | Funciona en hardware | `50n1d0-v08` (`Tono`) |
| Lectura de audio desde la SD por bloques | Escrita, con FatFs en SPI1 | `proyecto-03-v01` (`LectorSD`) |
| Grabación con el INMP441 | **No existe** (en Wokwi es un chip simulado) | — |
| Escritura en la SD | **No existe** | — |
| Mezcla de varios audios a la vez | **No existe** (el `Ampli` reproduce un solo sonido) | — |
| Attack, Release, Pitching, Reverb, Trémolo, Bit crushing, Ring modulator | **No existen** en hardware | — |
| Pantalla OLED en hardware | **No existe** (solo en Wokwi) | — |
| Integración de todo en un mismo firmware | **No existe** | — |

#### Memoria: el punto más crítico

Con el formato que ya usa el firmware (11.025 Hz, 16 bits, mono) cada segundo de audio ocupa **22.050 bytes (~21,5 KB)**.

| Qué | Tamaño | ¿Dónde cabe? |
| --- | ------ | ------------ |
| 1 grabación de 10 s | ~220 KB | En la RAM de la Pico 2 W (520 KB), pero deja poco margen. No cabe en una Pico 1 (264 KB). |
| 1 grabación de 30 s | ~660 KB | **No cabe en RAM.** Hay que grabarla directo a la SD y editarla leyéndola desde ahí. |
| 200 grabaciones de 30 s guardadas por separado | ~132 MB | Solo en la SD. |
| Mezcla completa de 10 min ya mezclada en un solo archivo | ~13,2 MB | En la SD, sin problema. La flash de la Pico 2 W es de 4 MB. |

**Consecuencias:**

1. La decisión de 30 s de v02 obliga a grabar y editar en *streaming* desde la SD. Volver a **10 s** (lo que todavía dice la mayor parte del README) permite tener la grabación completa en RAM mientras se edita, y simplifica mucho el loop de edición. Se recomienda volver a 10 s.
2. La tarjeta SD deja de ser opcional: es la única forma de cumplir "el `conjuntoDeAudios` debe quedar almacenado" al apagar. Falta la tarjeta microSD en el BOM.

#### Reproducción de la mezcla: mezclar al guardar, no al reproducir

Si los 200 audios se guardan como archivos separados y se mezclan en el momento de reproducir, con audios de 30 s repartidos al azar entre 60 segmentos habría en promedio **~10 audios sonando a la vez** y en algunos segmentos 20 o más. Leer 20 archivos distintos de la SD al mismo tiempo por SPI (~440 KB/s con saltos entre archivos) probablemente produzca cortes.

**Recomendación:** al presionar `guardarEdicion`, aplicar los efectos al audio y **sumarlo de una vez a un único archivo maestro de 10 minutos** en la SD. La reproducción solo lee ese archivo, que es un único flujo de 21,5 KB/s, algo trivial para la SD. Esto además calza con el concepto del README: el pescado cocinado no se puede "descocinar", y la mezcla queda de verdad irreversible. Guardar sería leer, sumar y reescribir ~220 KB (10 s) o ~660 KB (30 s), lo que tarda alrededor de 1 a 2 s. Se puede usar ese tiempo para la animación de guardado.

Al sumar 200 audios de 16 bits la señal se va a saturar. Hay dos caminos y es una decisión de diseño, no técnica:

- Bajar el nivel de cada audio nuevo antes de sumarlo (por ejemplo, proporcional a cuántos audios ya hay en ese segmento) para que la mezcla siga limpia.
- Aplicar una saturación suave (*soft clipping*) y dejar que la acumulación se vuelva ruido, que es coherente con la pregunta del proyecto.

En cualquier caso hay que limitar la suma (como ya hace `Ampli::actualizar()`) para que no se desborde y suene como chasquidos digitales.

Junto al archivo maestro hay que guardar un archivo pequeño con la cantidad de audios y qué segmentos están ocupados, para reconstruir la pantalla al encender.

#### Micrófono INMP441

- La librería `pico_audio_i2s` de pico-extras que ya usa el proyecto **solo sirve para salida**. Para el micrófono hace falta un programa PIO de entrada I2S aparte (hay ejemplos públicos para RP2040/RP2350). La Pico 2 W tiene 3 bloques PIO con 4 máquinas cada uno, así que alcanza para micrófono y DAC al mismo tiempo.
- El INMP441 entrega 24 bits en una palabra de 32. Hay que desplazarlo a 16 bits, quitar el offset DC y aplicar ganancia (la voz a unos 30 cm suele quedar baja). La idea de `ganancia` por sonido que ya existe en `Audio.h` sirve, pero calculada al terminar la grabación.
- 11.025 Hz está dentro del rango de muestreo del INMP441. El audio queda con un ancho de banda de ~5,5 kHz: la voz se entiende pero suena lo-fi, lo que es coherente con el proyecto.
- Micrófono y parlante van en la misma caja. Como la mezcla se detiene al grabar (decisión 11 de v02), no hay riesgo de acople. Hay que mantenerlo así.

#### Efectos: costo de procesamiento

El RP2350 corre a 150 MHz con FPU de precisión simple. A 11.025 Hz hay **~13.600 ciclos por muestra**, suficiente para encadenar los 9 efectos en tiempo real sobre un solo audio.

| Efecto | Dificultad | Comentario |
| ------ | ---------- | ---------- |
| Attack / Release | Baja | En un audio de 10 s grabado, son un *fade in* y un *fade out*. Hay que definir el rango en segundos de cada slider. |
| Trémolo | Baja | Multiplicar por una onda lenta. |
| Bit crushing | Baja | Reducir bits y/o repetir muestras. |
| Ring modulator | Baja | Multiplicar por una senoidal. |
| High-pass | Hecho | Es el lado brillante de `Tono`. Sigue sin estar en la tabla de *Modificadores*. |
| Velocidad | Hecho | `Velocidad`. Al bajar a 0,5x un audio de 10 s dura 20 s y ocupa 2 segmentos: el archivo maestro lo resuelve solo. |
| Reverb | Media | Un reverb tipo Schroeder (4 combs + 2 all-pass) usa unos 30 a 60 KB de RAM a esta frecuencia. Cabe en la Pico 2 W junto a una grabación de 10 s, pero no junto a una de 30 s en RAM. |
| Pitching sin cambiar la duración | **Alta** | Es el único efecto realmente difícil (requiere un *pitch shifter* granular o similar). Si no hay tiempo, conviene reemplazarlo o fusionarlo con Velocidad, que ya cambia el tono. |

Se recomienda que los efectos tengan una sola implementación que sirva para dos cosas: escuchar en tiempo real durante la edición y procesar el audio completo al guardar. Así lo que se escucha es exactamente lo que se guarda.

#### Pantalla y tiempos del loop principal

- Enviar un cuadro completo a la OLED de 128×64 por I2C a 400 kHz toma ~23 a 25 ms. El `Ampli` trabaja con buffers de 256 muestras (~23 ms cada uno) y el `while` de `main.cpp` tiene que alimentarlos sin pausa. Una actualización de pantalla bloqueante puede cortar el audio.
- **Recomendación:** pasar el audio al **segundo núcleo** (`multicore_launch_core1`) y dejar en el primero los botones, los LEDs y la pantalla. Otra opción es actualizar solo las zonas que cambian de la pantalla. Esto conviene decidirlo antes de integrar todo.
- La OLED amarilla y azul tiene las primeras 16 filas en amarillo, lo que calza con poner el contador y la memoria arriba y la grilla de 60 segmentos abajo.

#### Pines (tabla de *Conexiones* con la Pico 2 W)

- SD en GPIO 2 (SCK), 3 (MOSI) y 16 (MISO): los tres son pines válidos de **SPI0**; el CS (GPIO 9) es por software. Funciona, pero no coincide con `LectorSD` de `proyecto-03-v01`, que usa **SPI1 en 8 a 11**. Esos pines chocan con `lucecitasSCHP` (8), `botonesS2` (10) y `perillaS2` (11). Hay que elegir una sola asignación.
- DAC en GPIO 20 (DIN), 21 (BCK) y 22 (LCK): BCK y LCK son consecutivos, como exige `pico_audio_i2s`. Funciona. El LCK sigue sin estar en la tabla.
- Micrófono en GPIO 27 y 28: funciona con PIO, pero ocupa 2 de los 3 pines con ADC. Como las perillas pasan por el 74HC4051 a GPIO 26 no hay conflicto en el diseño final. Sí lo hay con `50n1d0-v08`, que usa 26, 27 y 28 como potenciómetros directos.
- Pantalla en GPIO 4 y 5: I2C0 válido.
- GPIO 23, 24, 25 y 29 los usa el chip inalámbrico de la Pico 2 W; la tabla no los ocupa. Bien.
- En total caben todos los pines; no hace falta otro microcontrolador.

#### Hardware y BOM

1. **Amplificador distinto en código y BOM.** `50n1d0-v08` está escrito para un **MAX98357A** (DAC + amplificador I2S en una sola placa). El BOM y las conexiones dicen PCM5102A + PAM8302. Si el MAX98357A ya funciona, simplifica el circuito y reemplaza dos placas. Hay que decidir uno y actualizar el BOM.
2. **Brillo de los LEDs sin PWM.** El 74HC595 no tiene PWM, pero sí tiene el pin **OE** (activo en bajo). Si se conecta OE a un GPIO con PWM, se controla el brillo de los 9 LEDs a la vez. Eso permite hacer la animación de "aumentan su brillo y luego se apagan" de *Luces* sin simularla por software.
3. **Resistencias de los botones.** `BotonGrupo1` necesita pull-down externa. Con el CD74HC4067 basta **una sola resistencia de pull-down en el pin SIG**, no una por botón.
4. **Faltan en el BOM:** tarjeta microSD, switch de encendido, resistencias de los LEDs y del pull-down, cables, alimentación (cable USB o batería con su cargador) y la carcasa.
5. **Cantidades.** El kit de botones trae 5 unidades a $1.500; para 12 botones hacen falta 3 kits. El BOM lista 2 CD74HC4067 y se usa uno (ya señalado en v01). Conviene aclarar si la columna *Valor* es por unidad o total. La suma de la columna tal como está da **~$50.116**.
6. **Módulo SD.** Muchos módulos lectores de SD baratos traen un regulador a 3,3 V y conversor de nivel pensados para 5 V. Si se alimentan con los 3,3 V de la Pico pueden fallar. Hay que alimentarlo desde VBUS (5 V) o confirmar que el módulo comprado acepta 3,3 V.
7. **Consumo.** El parlante de 3 W con el amplificador puede pedir picos de 0,5 a 0,8 A a 5 V. Por USB de un computador puede quedar justo; conviene un cargador de pared de al menos 1 A.
8. **Envíos.** Los componentes de AliExpress (DAC, amplificador, sliders, potenciómetros, LEDs, PCB) suelen tardar de 2 a 6 semanas en llegar a Chile. Si todavía no están comprados, es el principal riesgo de calendario. Las alternativas son afel.cl o mechatronicstore.cl.

#### Apagado y persistencia

- El switch se lee como una entrada (C12 del multiplexor), así que la Pico sigue encendida en "suspensión". Eso es bueno: permite terminar de escribir en la SD antes de "apagar".
- Si en algún momento el switch corta la alimentación de verdad, apagar durante una escritura puede **corromper la tarjeta**. Hay que cerrar el archivo (`f_close` / `f_sync`) apenas termine cada guardado y no escribir nada fuera de ese momento.

#### Aleatoriedad

La Pico 2 W tiene generador de números aleatorios por hardware. `get_rand_32()` de la librería `pico_rand` del SDK reemplaza al *xorshift* de v02 sin necesidad de semilla.

#### Riesgos ordenados

| # | Riesgo | Impacto | Mitigación |
| - | ------ | ------- | ---------- |
| 1 | Grabación con INMP441 aún no probada | Sin esto no hay proyecto | Probarla **ya**, aislada: grabar 10 s y reproducirlos por el ampli. |
| 2 | 30 s no caben en RAM | Edición en tiempo real compleja | Volver a 10 s. |
| 3 | Mezclar muchos audios al reproducir | Cortes de audio | Archivo maestro de 10 min mezclado al guardar. |
| 4 | Escritura en SD sin probar | No se guarda nada | Probar escritura junto a la lectura que ya existe. |
| 5 | Pantalla bloquea el audio | Cortes de audio | Audio en el núcleo 1. |
| 6 | Pitching sin cambiar duración | Efecto incompleto | Dejarlo para el final o reemplazarlo. |
| 7 | Compras internacionales | Atraso | Comprar local lo que falte. |
| 8 | Integrar v08, la SD y la lógica de v02 | Trabajo no estimado | Partir de `50n1d0-v08` e ir sumando de a una pieza. |

#### Orden de trabajo sugerido

1. Grabar 10 s con el INMP441 a RAM y reproducirlos por el ampli (sin efectos ni SD).
2. Guardar esa grabación en la SD y volver a leerla después de reiniciar.
3. Crear el archivo maestro de 10 min: guardar = sumar en un segmento al azar; reproducir = leer el maestro en loop.
4. Pasar la lógica de modos de `proyecto-03-v02` (botones por multiplexor, LEDs por 74HC595, sliders por 74HC4051) al firmware real.
5. Agregar los efectos de a uno, primero los de dificultad baja.
6. Pantalla OLED.
7. Reverb y Pitching al final.

Si los pasos 1 a 3 funcionan, el proyecto es viable. Lo demás es interfaz y efectos, donde el grupo ya demostró avance.

### v04 — adaptación a Daisy Seed

Cómo pasar el proyecto de la Raspberry Pi Pico 2 W a una **Electrosmith Daisy Seed**. Los datos de la placa salen del [datasheet de la Daisy Seed v1.2.0](https://daisy.nyc3.cdn.digitaloceanspaces.com/products/seed/Daisy_Seed_datasheet.pdf) (18/03/2026). Según ese documento, las revisiones de hardware Rev4, Rev5 y Rev7 son compatibles pin a pin, así que la tabla de pines sirve para cualquiera de ellas. libDaisy detecta la revisión sola.

#### Decisiones tomadas

| # | Tema | Decisión |
| - | ---- | -------- |
| 1 | Placa | Daisy Seed (datasheet v1.2.0), no la Seed3. |
| 2 | Audio | Se usa el códec de la Daisy. Entra un micrófono electret con preamplificador por **Audio In 1** y sale por **Audio Out 1** hacia el PAM8302. Se eliminan el INMP441 y el PCM5102A. |
| 3 | Tarjeta SD | Lector microSD por **SDMMC de 4 bits** (D1 a D6), que es lo que soporta libDaisy. Se reemplaza el módulo SPI de afel.cl. |
| 4 | Interfaz | Se eliminan el CD74HC4067 y el 74HC4051. Las perillas y los sliders van directo al ADC y los botones directo a GPIO. Los LEDs siguen por los 74HC595. |
| 5 | Entorno | C++ con **libDaisy** y **DaisySP**. |

#### Qué cambia respecto de la Pico 2 W

| Tema | Pico 2 W | Daisy Seed | Consecuencia |
| ---- | -------- | ---------- | ------------ |
| Procesador | RP2350, 150 MHz | STM32H750 (Cortex-M7), 480 MHz | Sobra capacidad para encadenar los 9 efectos, incluidos Reverb y Pitching. |
| RAM | 520 KB | 64 MB de SDRAM | La mezcla completa de 10 min **cabe en RAM**. Deja de existir el problema de memoria de v03. |
| Entrada de audio | Micrófono I2S (INMP441) por PIO | Códec propio, entrada de **línea** (AC, 3,6 Vpp ≈ 1 Vrms) | Hace falta un preamplificador de micrófono. No hay que escribir un programa PIO. |
| Salida de audio | DAC I2S (PCM5102A) | Códec propio, salida de línea (0 dBFS = 1 Vrms, 100 Ω) | La salida va directo al PAM8302. |
| Entradas analógicas | 3 ADC | 12 ADC de 16 bits | Las 5 perillas y sliders entran sin multiplexor. |
| GPIO | 26 | 31 | Los 13 botones entran sin multiplexor. |
| Alimentación | USB 5 V | USB o VIN de **5 V a 17 V** | Se puede usar una sola fuente de 5 V para la Daisy y el amplificador. |
| Tolerancia de los pines | 3,3 V | 5 V, salvo D17, D18, D21, D22 y D23 (solo 3,3 V) | Ninguna señal del proyecto supera 3,3 V, así que no hay riesgo. Igual no hay que conectar nada de 5 V a esos pines. |

#### Tabla de pines optimizada

Criterios usados:

- Los pines con función fija (SDMMC en D1 a D6, I2C1 en D11 y D12, ADC en A0 a A4) se usan para eso.
- Los 9 botones de efecto quedan en **pines físicos consecutivos (27 a 35)**, en el mismo orden que en la interfaz. Así el cableado de la zona de edición es un solo bloque.
- Los botones usan la **resistencia pull-up interna** de la Daisy y el otro lado del botón va a GND, como en el datasheet (figura 1.5). Desaparecen las resistencias externas.
- El 74HC595 queda en D7, D8 y D10, que también son los pines del SPI1 por hardware. Se puede manejar por software (bit-bang) o por SPI1 sin recablear.
- El OE del 74HC595 pasa a un pin con timer (D14, `TIM4_CH2`) para controlar el brillo de los LEDs, como se sugirió en v03. Es opcional: si no se usa, OE va a GND.

| Pin físico | Pin Daisy | Función | Se conecta a | Nombre | Antes en la Pico |
| ---------- | --------- | ------- | ------------ | ------ | ---------------- |
| 1 | D0 | GPIO entrada (pull-up) | Switch de encendido | `SwitchEncendido` | CD74HC4067 C12 |
| 2 | D1 | SDMMC1_D3 | microSD DAT3 (+ pull-up 47 kΩ) | `sdD3` | — |
| 3 | D2 | SDMMC1_D2 | microSD DAT2 (+ pull-up 47 kΩ) | `sdD2` | — |
| 4 | D3 | SDMMC1_D1 | microSD DAT1 (+ pull-up 47 kΩ) | `sdD1` | — |
| 5 | D4 | SDMMC1_D0 | microSD DAT0 (+ pull-up 47 kΩ) | `sdD0` | GPIO 16 (`sdDO`) |
| 6 | D5 | SDMMC1_CMD | microSD CMD (+ pull-up 47 kΩ) | `sdCMD` | GPIO 3 (`sdDI`) |
| 7 | D6 | SDMMC1_CK | microSD CLK (sin pull-up) | `sdCLK` | GPIO 2 |
| 8 | D7 | GPIO salida | 74HC595 STCP (pin 12) | `lucecitasSTCP` | GPIO 7 |
| 9 | D8 | GPIO salida (SPI1_SCK) | 74HC595 SHCP (pin 11) | `lucecitasSCHP` | GPIO 8 |
| 10 | D9 | — | **Libre** | — | — |
| 11 | D10 | GPIO salida (SPI1_MOSI) | 74HC595 DS (pin 14) del primero | `lucecitasDS` | GPIO 6 |
| 12 | D11 | I2C1_SCL | Pantalla OLED SCL | `pantallaSCL` | GPIO 5 |
| 13 | D12 | I2C1_SDA | Pantalla OLED SDA | `pantallaSDA` | GPIO 4 |
| 14 | D13 | GPIO entrada (pull-up) | Botón reproducir | `botonReproducir` | CD74HC4067 C11 |
| 15 | D14 | GPIO salida PWM (TIM4_CH2) | OE (pin 13) de ambos 74HC595 | `lucecitasOE` | — (nuevo, opcional) |
| 16 | Audio In 1 | Entrada de audio | Salida del preamplificador del micrófono | `micIn` | INMP441 en GPIO 19, 27 y 28 |
| 17 | Audio In 2 | Entrada de audio | **Libre** | — | — |
| 18 | Audio Out 1 | Salida de audio | PAM8302 A+ (A− a GND) | `audioOut` | PCM5102A en GPIO 20, 21 y 22 |
| 19 | Audio Out 2 | Salida de audio | **Libre** | — | — |
| 20 | AGND | Tierra analógica | Unir a DGND (pin 40), obligatorio según el datasheet | — | — |
| 21 | +3V3A | 3,3 V analógico (solo salida) | Perillas, sliders y preamplificador del micrófono | — | — |
| 22 | A0 / D15 | ADC | Perilla de volumen general | `volumenGeneral` | 74HC4051 Q0 |
| 23 | A1 / D16 | ADC | Perilla de volumen específico | `volumenEspecifico` | 74HC4051 Q1 |
| 24 | A2 / D17 | ADC | Slider de la sección 1 (efectos 0 a 2) | `fx0al2` | 74HC4051 Q4 |
| 25 | A3 / D18 | ADC | Slider de la sección 2 (efectos 3 a 5) | `fx3al5` | 74HC4051 Q3 |
| 26 | A4 / D19 | ADC | Slider de la sección 3 (efectos 6 a 8) | `fx6al8` | 74HC4051 Q2 |
| 27 | D20 | GPIO entrada (pull-up) | Botón Attack | `fxAttack` | CD74HC4067 C0 |
| 28 | D21 | GPIO entrada (pull-up) | Botón Release | `fxRelease` | CD74HC4067 C1 |
| 29 | D22 | GPIO entrada (pull-up) | Botón High-pass | `fxHighPassF` | CD74HC4067 C2 |
| 30 | D23 | GPIO entrada (pull-up) | Botón Pitching | `fxPitching` | CD74HC4067 C3 |
| 31 | D24 | GPIO entrada (pull-up) | Botón Reverb | `fxReverb` | CD74HC4067 C4 |
| 32 | D25 | GPIO entrada (pull-up) | Botón Trémolo | `fxTremolo` | CD74HC4067 C5 |
| 33 | D26 | GPIO entrada (pull-up) | Botón Bit crushing | `fxBitCrushing` | CD74HC4067 C6 |
| 34 | D27 | GPIO entrada (pull-up) | Botón Ring modulator | `fxRingModulator` | CD74HC4067 C7 |
| 35 | D28 | GPIO entrada (pull-up) | Botón Velocidad | `fxVelocidad` | CD74HC4067 C8 |
| 36 | D29 | GPIO entrada (pull-up) | Botón guardar | `guardarEdicion` | CD74HC4067 C9 |
| 37 | D30 | GPIO entrada (pull-up) | Botón grabar | `botonGrabar` | CD74HC4067 C10 |
| 38 | +3V3D | 3,3 V digital (solo salida) | VCC de los 74HC595, la OLED y la microSD | — | — |
| 39 | VIN | Alimentación (5 V a 17 V) | Fuente externa de 5 V | — | — |
| 40 | DGND | Tierra digital | GND común de todo el circuito | — | — |

**Resumen:** se usan 30 de los 31 GPIO y queda libre D9. También quedan libres Audio In 2 y Audio Out 2. D29 y D30 son los pines del segundo USB; mientras no se use ese USB funcionan como GPIO normales. La programación y el monitor serial van por el micro USB de la placa.

Las LEDs no cambian: siguen en Q0 a Q7 del primer 74HC595 y en Q0 del segundo, encadenado desde Q7S. Lo único nuevo es el OE.

#### Audio: conexión del micrófono y del parlante

- **Micrófono.** La entrada de la Daisy es de línea (unos 1 Vrms). Un micrófono electret solo entrega milivolts, así que necesita un preamplificador, por ejemplo un módulo MAX9814 con control automático de ganancia. Se alimenta desde +3V3A (pin 21) para tener menos ruido y su salida va a Audio In 1 (pin 16). La entrada de la Daisy está acoplada en AC, así que el offset DC del módulo no es problema.
- **Parlante.** Audio Out 1 (pin 18) va a A+ del PAM8302 y A− va a AGND. El PAM8302 se alimenta con los 5 V de la fuente externa, no con la Daisy, porque la Daisy no tiene una salida de 5 V.
- **Volumen.** Los dos volúmenes se aplican por software, multiplicando la señal. No hacen falta potenciómetros de audio.
- **Acople.** Sigue valiendo lo de v03: la mezcla se detiene mientras se graba, así que el parlante no se mete en el micrófono.

#### Alimentación y tierras

- Una fuente de 5 V (al menos 1 A, por el parlante de 3 W) alimenta VIN (pin 39) y el PAM8302. El datasheet indica que es seguro conectar VIN y el USB al mismo tiempo, así que se puede programar con la fuente conectada.
- **AGND (20) y DGND (40) tienen que estar unidos.** El datasheet lo exige en todas las aplicaciones.
- Hay que separar lo analógico (perillas, sliders, micrófono) en +3V3A y lo digital (74HC595, OLED, microSD) en +3V3D.

#### Tarjeta microSD por SDMMC

- Hace falta un lector microSD **sin regulador ni conversor de nivel**, que deje accesibles las 4 líneas de datos (DAT0 a DAT3), CMD y CLK, alimentado a 3,3 V. Los módulos SPI baratos, como el del BOM actual, traen un buffer que no deja funcionar el modo SDMMC.
- El datasheet pide **pull-ups de 47 kΩ** en DAT0 a DAT3 y CMD, pero no en CLK. En la figura 1.6 la alimentación de esas resistencias aparece como "21 +3V3_D", y el pin 21 es +3V3A según la tabla 2. Esto se señala más abajo como duda.
- Los cables entre la Daisy y la SD tienen que ser cortos y de largo parecido (el datasheet de la Seed3 recomienda menos de 120 mm y menos de 10 mm de diferencia entre líneas). Si en protoboard falla el modo de 4 bits, se puede usar el **modo de 1 bit** desconectando DAT1 a DAT3, a cambio de menos velocidad.
- En libDaisy se usan `SdmmcHandler` y `FatFSInterface`.

#### Equivalencias de código: Pico SDK → libDaisy

| Parte | Pico SDK (actual) | libDaisy / DaisySP |
| ----- | ----------------- | ------------------ |
| Inicio | `stdio_init_all()` | `DaisySeed hw; hw.Init();` |
| Botones | `BotonGrupo1` con multiplexor y pull-down externa | `Switch` (incluye anti-rebote) con pull-up interna. **La lógica se invierte**: presionado = LOW. |
| Perillas y sliders | `hardware_adc` + 74HC4051 | `AdcChannelConfig::InitSingle()` por pin y `hw.adc.GetFloat(i)` (0,0 a 1,0) |
| LEDs | 74HC595 manual | El mismo 74HC595 con `GPIO` (bit-bang) o `SpiHandle` en SPI1 |
| Pantalla | `hardware_i2c` | `OledDisplay` con el driver SSD1306 por I2C de libDaisy (`dev/oled_ssd130x.h`) |
| Audio | `pico_audio_i2s` + PIO para el micrófono | `hw.StartAudio(callback)`. El callback recibe la entrada y escribe la salida en bloques. |
| SD | FatFs en SPI1 (`LectorSD`) | `SdmmcHandler` + `FatFSInterface` |
| Audio en RAM | Arreglos en SRAM | Buffers con `DSY_SDRAM_BSS` en los 64 MB de SDRAM |
| Segundo núcleo | `multicore_launch_core1` | **No hace falta.** El audio corre en una interrupción (DMA), así que una actualización lenta de la pantalla en el `while` no corta el sonido. |
| Aleatoriedad | `get_rand_32()` | Generador por hardware del STM32 (`daisy::Random`) |
| Efectos | `Velocidad`, `Tono` propios | DaisySP trae `Svf` (high-pass), `Tremolo`, `Decimator` (bit crushing), `PitchShifter`, `Oscillator` (para el ring modulator) y `ReverbSc`. En versiones recientes `ReverbSc` está en el paquete aparte **DaisySP-LGPL**. |

Los nombres de clases de libDaisy y DaisySP hay que confirmarlos con la versión que se descargue.

#### Puntos de v03 que cambian

| v03 | Con la Daisy Seed |
| --- | ----------------- |
| 30 s no caben en RAM; se recomendaba volver a 10 s | 30 s caben de sobra: unos 5,8 MB a 48 kHz en `float`. Volver a 10 s deja de ser necesario por memoria. |
| Archivo maestro de 10 min en la SD, leído en streaming | El maestro puede vivir **completo en la SDRAM** mientras la máquina está encendida y copiarse a la SD solo al guardar. |
| Micrófono por PIO, sin código existente | Lo resuelve el códec. Ya no hace falta PIO. |
| Pantalla bloquea el audio; pasar el audio al núcleo 1 | No aplica: el audio va por interrupción. |
| Pitching difícil | DaisySP trae `PitchShifter`. Pasa de dificultad alta a media. |
| Conflicto de pines entre `LectorSD` (SPI1 en GPIO 8 a 11) y la tabla de conexiones | No aplica: la SD tiene pines propios (D1 a D6). |
| Código en hardware real (`50n1d0-v08`, `proyecto-03-v01`) | **Hay que reescribirlo** para libDaisy. La lógica (modos, estados de LEDs, `Velocidad`, `Tono`) se puede portar, pero el acceso al hardware cambia completo. |

#### Cambios en el BOM

| Acción | Componente | Motivo |
| ------ | ---------- | ------ |
| Sale | Raspberry Pi Pico 2 W | La reemplaza la Daisy Seed. |
| Sale | Micrófono I2S INMP441 | Se usa la entrada del códec. |
| Sale | PCM5102A | Se usa la salida del códec. |
| Sale | CD74HC4067 (×2) | Los botones van directo a GPIO. |
| Sale | 74HC4051 | Las perillas y sliders van directo al ADC. |
| Sale | Lector SD SPI (afel.cl) | No es compatible con SDMMC. |
| Entra | Daisy Seed | Placa principal. |
| Entra | Preamplificador de micrófono electret (p. ej. MAX9814) | La entrada de la Daisy es de línea. |
| Entra | Lector microSD con SDMMC de 4 bits, 3,3 V, sin conversor de nivel | Ver la sección de la tarjeta microSD. |
| Entra | 5 resistencias de 47 kΩ | Pull-ups de la SD. |
| Entra | Fuente de 5 V y al menos 1 A, con su conector | Alimenta VIN y el PAM8302. |
| Se mantiene | PAM8302, parlante, OLED, 74HC595 (×2), botones, potenciómetros, sliders, LEDs y sus resistencias | Sin cambios. |

No se agregan precios porque no se han cotizado la Daisy Seed, el preamplificador ni el lector en Chile.

#### Dudas pendientes (a definir por el grupo)

1. **Frecuencia de muestreo y formato de la mezcla.** Determina cuánto ocupa el maestro de 10 min en la SDRAM (64 MB): 48 kHz en 16 bits son ~57,6 MB (justo), 32 kHz en 16 bits son ~38,4 MB, y en `float` a 48 kHz (~115 MB) no cabe.
2. **Duración de la grabación (10 o 30 s).** La memoria ya no obliga a elegir 10 s, así que es una decisión de diseño.
3. **LED de Velocidad.** Puede seguir en el segundo 74HC595 (como ahora) o pasar directo a D9, que está libre, y eliminar ese integrado. Si pasa a D9, su brillo no lo controlaría el OE de los 595.
4. **Alimentación de los pull-ups de la SD.** La figura 1.6 del datasheet dice "21 +3V3_D", pero el pin 21 es +3V3A. Hay que confirmar si se conectan a +3V3D (pin 38), que sería lo coherente para una señal digital.
5. **Corriente disponible en +3V3A y +3V3D.** El datasheet no indica cuánta corriente entregan. Con la OLED, la SD y los 74HC595 en +3V3D conviene medirla o consultarla antes de cerrar el circuito.
6. **Modelo de lector microSD y de preamplificador.** Falta elegir uno disponible en Chile que cumpla las condiciones de arriba.
7. **Brillo de los LEDs por OE.** Si se usa, hay que confirmar que `PWMHandle` de libDaisy soporta TIM4 en D14. Si no, el PWM se puede hacer por software en el mismo pin.

## Bibliografía

* Analogue Media Technologies. (2025, 18 de marzo). *C-20 black audio cassettes*. https://www.duplication.com/c-20-black-audio-cassettes.html
* chrisk. (2024, 29 de febrero). *Kaleidoloop returns!* [Publicación en foro]. Critter & Guitari Forum. https://forum.critterandguitari.com/t/kaleidoloop-returns/10321
* @creative-stuff. (s.f.). *Inexpensive preamp with mic (updated)* [Video]. YouTube. https://youtube.com/shorts/euH0vpYYxks
* Hologram Electronics. (s.f.). *Microcosm: Granular looper & glitch pedal*. https://www.hologramelectronics.com/pages/microcosm
* The King of Gear. (s.f.). *TKOG Mini Glitch stutter/looper*. Electric Mojo Guitars. https://electricmojoguitars.com/products/tkog-mini-glitch
* Mad Valley. (s.f.). *Staggered light performance on the OP-1 and Hologram Microcosm* [Video]. YouTube. https://www.youtube.com/watch?v=8vhdkyEW5As
* Miyara, F. (2001, marzo-abril). El sonido, la música y el ruido. *Tecnopolitan*. https://www.fceia.unr.edu.ar/acustica/biblio/sonmurui.pdf
* Real Academia Española. (s.f.). Audio. En *Diccionario de la lengua española* (23.ª ed., versión 23.8.1 en línea). Recuperado el 20 de noviembre de 2026, de https://dle.rae.es/audio
* Schafer, R. M. (s.f.). *Nunca vi un sonido* [Documento PDF]. https://estefaniasoundscape.wordpress.com/wp-content/uploads/2017/10/nunca-vi-un-sonido_r-murray-schafer.pdf
* Shojaei, A. M. (2023, 15 de abril). *74HC595 with Arduino: How it works & how to use [Full guide]*. ElectroPeak. https://electropeak.com/learn/74hc595-with-arduino-how-it-works-how-to-use-full-guide/
* Sonido. (s.f.). En *Wikipedia*. Recuperado el 20 de noviembre de 2026, de https://es.wikipedia.org/wiki/Sonido
* Techinn. (s.f.). *Teenage Engineering sintetizador OP-1 field*. Tradeinn. https://www.tradeinn.com/techinn/es/teenage-engineering-sintetizador-op-1-field/143706579/p
* Turbulent Audio. (s.f.). *NYQUIST bitcrusher*. NotPedals. https://notpedals.com/products/nyquist
