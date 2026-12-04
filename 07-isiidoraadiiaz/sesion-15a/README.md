# sesion-15a

## apuntes sesión

Hoy seguimos revisando qué necesitamos para pasar nuestro proyecto a físico.

Le mandamos nuestro README a Claude para revisar un poco la factibilidad de todo lo que estábamos proponiendo y, a partir de sus comentarios y de lo que conversamos con los profes, fuimos corrigiendo varias cosas.

También actualizamos el Excel con los BOM, para tener mucho más claro:

Qué componentes necesitamos.

Qué cosas ya tenemos.

Qué tenemos que comprar.

Qué cosas cambiaron respecto a lo que habíamos pensado antes.

Básicamente estamos pasando de:

esto debería funcionar

a:

oki pero ¿QUÉ necesitamos realmente para que funcione? JAJJA

Cómo vamos a resolver el audio

Esta parte tuvo un pequeño plot twist durante la clase jj.

Primero los profes nos dijeron que necesitábamos un DFPlayer Mini y que sacáramos el lector de microSD que teníamos considerado.

PERO después revisaron nuevamente nuestro BOM y nos corrigieron esa indicación.

Así que finalmente seguimos con el lector de microSD por SPI.

La razón es que necesitamos que la Raspi pueda hacer dos cosas con la misma tarjeta:

LEER
↓
cuentos + música + mensaje

ESCRIBIR
↓
grabación nueva del cuidador

Entonces no solamente necesitamos reproducir archivos que ya existen, sino también poder guardar un archivo nuevo cuando el cuidador grabe su mensaje.

Guardar las grabaciones

La idea es guardar el mensaje del cuidador como un archivo:

WAV

Y desde esa misma tarjeta SD reproducir:

Los cuentos.

La música.

El mensaje grabado por el cuidador.

Así podemos tener todos nuestros archivos de audio almacenados en un mismo lugar.

Cambio de amplificador

También dejamos anotado cambiar el amplificador que teníamos pensado originalmente.

Antes teníamos:

PAM8403

y ahora vamos a probar con:

MAX98357A

El MAX98357A recibe el audio digital mediante I2S y después lo amplifica para poder enviarlo al parlante.

Entonces, muy resumido, la cadena sería algo así:

archivo de audio
      ↓
Raspi
      ↓
I2S
      ↓
MAX98357A
      ↓
parlante
      ↓
SONIDO!!

Pantalla y microSD

También nos recomendaron conectar la pantalla y la tarjeta SD en buses SPI diferentes.

La idea sería:

Pantalla → SPI0

microSD → SPI1

Esto serviría para evitar que las actualizaciones de la pantalla interrumpan la lectura del audio desde la tarjeta.

Porque claramente no queremos que por mostrar algo bonito en la pantalla el audio empiece a morir JAJJA.

Esto igual lo vamos a tener que probar cuando tengamos los componentes físicos.

Micrófono y grabación

También avanzamos MUCHO en cómo podría funcionar la grabación.

Decidimos que se podrá conectar un micrófono que tenga el botón de grabación ahí mismo.

Esta solución salió con ayuda de los professs y siento que simplifica muchísimo la interacción que veníamos pensando.

La idea sería:

conectar micrófono
       ↓
acercarlo
       ↓
mantener botón presionado
       ↓
GRABANDO
       ↓
soltar botón
       ↓
terminar grabación

Después el cuidador puede desconectar el micrófono y guardarlo.

Esto nos gusta porque deja los controles de grabación físicamente fuera del alcance del niño cuando no se están utilizando.

Entonces seguimos manteniendo esa separación que queríamos entre:

NIÑO → escuchar contenidos

CUIDADOR → crear grabación

pero ahora de una manera mucho más simple.

Cómo tenemos que grabar el audio

Acá empezamos a entrar en cosas más técnicas jj.

Para grabar tenemos que tomar las muestras del micrófono a un ritmo fijo.

Para voz nos recomendaron trabajar entre:

8 kHz — 16 kHz

O sea, tenemos que ir tomando muestras del sonido muchas veces por segundo y, MUY IMPORTANTE, tratar de que el tiempo entre una muestra y otra sea constante.

Porque si hacemos algo tipo:

tomar muestra
↓
esperar
↓
tomar muestra
↓
esperar

dentro de un loop con pausas que no sean completamente regulares, podríamos terminar teniendo tiempos distintos entre las muestras.

Y eso puede hacer que después el audio suene mal.

Librería para el micrófono

Nos recomendaron revisar:

microphone-library-for-pico

porque tiene ejemplos para trabajar con distintos tipos de micrófonos, incluyendo:

Micrófonos analógicos.

Micrófonos PDM.

Esto nos puede servir como referencia para no tener que inventar toda la grabación desde cero.

ADC + FIFO + DMA

También quedó anotado utilizar:

ADC + FIFO + DMA

para mantener la captura del audio constante.

Por lo que entendí:

ADC

El ADC permite convertir la señal analógica que llega desde el micrófono en información digital que la Raspi pueda utilizar.

sonido
↓
micrófono
↓
señal analógica
↓
ADC
↓
dato digital

FIFO

El FIFO funciona como una especie de espacio donde las muestras pueden ir quedando ordenadas temporalmente mientras se procesan.

DMA

Y el DMA nos ayuda a mover esos datos sin tener que estar controlando manualmente cada muestra desde el programa principal.

Entonces la idea de usar estas cosas juntas es lograr que la grabación sea mucho más constante y que la Raspi pueda seguir capturando audio sin depender tanto de que nuestro loop sea perfecto.

Esta parte todavía la tenemos que probar EN LA VIDA REAL jajaja.

Búfer de audio

También necesitamos utilizar un búfer para la grabación.

Nos recomendaron que pueda guardar por lo menos:

0.5 segundos de audio

O sea, medio segundo.

Por lo que entendí, el búfer funciona como una especie de espacio temporal donde vamos guardando las muestras antes de escribirlas definitivamente en la tarjeta SD.

Más o menos:

MICRÓFONO
    ↓
muestras
    ↓
BÚFER
    ↓
microSD

Esto es importante porque la tarjeta SD puede tener pequeñas pausas mientras escribe.

Si dependiéramos directamente de ella todo el tiempo, alguna de esas pausas podría interrumpir nuestra grabación.

Con el búfer podemos seguir recibiendo muestras mientras la SD hace sus cosas.

Reservar el archivo antes de grabar

Otra recomendación fue reservar el tamaño completo del archivo antes de empezar la grabación.

Por lo que entendí, esto también ayuda a evitar que la tarjeta tenga que ir buscando espacio mientras estamos grabando.

Entonces la idea sería preparar el espacio primero y después empezar a llenarlo con la información del audio.

reservar espacio
      ↓
empezar grabación
      ↓
guardar muestras
      ↓
crear WAV

Esto sigue siendo algo que tenemos que probar con los componentes físicos para ver cómo funciona realmente.

Materiales y BOM

También seguimos trabajando en nuestro Excel y corrigiendo el BOM.

Agregamos algunas cosas que nos estaban faltando, como:

Resistencias.

Placa perforada.

Componentes relacionados con el audio.

Cosas necesarias para montar las conexiones.

La placa perforada nos serviría para ordenar y montar las conexiones cuando pasemos del prototipo más suelto a una versión más física.

Porque eventualmente tenemos que dejar de vivir con cables flotando por todas partes JAJJA.

Cambio de botones

También cambiamos los pulsadores que teníamos considerados originalmente.

Ahora queremos utilizar botones tipo tecla, idea de Carlo!!

Nos gusta más esta opción porque queremos que los botones principales sean fáciles de identificar y presionar para el niño.

Entonces seguimos teniendo nuestros tres controles principales:

CUENTOS

MÚSICA

GRABACIONES

pero tenemos que probar físicamente cómo se sienten estos nuevos botones y cómo funcionan dentro de la carcasa.

Carcasa

También empezamos a definir mejor los materiales para imprimir nuestra carcasa.

Elegimos trabajar con PETG y dejamos dos filamentos considerados:

Café té.

Lila mate.

Los agregamos directamente a nuestra lista de compras junto con los demás componentes electrónicos.

Así podemos empezar a ordenar mejor:

qué tenemos
+
qué falta
+
qué hay que comprar
+
cuánto nos va a salir todo

Porque ya estamos entrando oficialmente en la etapa donde cada idea bonita viene acompañada de:

oki cuánto cuesta JAJJA

Cómo queda el sistema por ahora

Después de todas las correcciones de hoy, nuestro sistema empieza a verse más o menos así:

                RASPBERRY PI PICO
                       │
        ┌──────────────┼──────────────┐
        │              │              │
     PANTALLA        microSD       MICRÓFONO
      SPI0            SPI1            │
        │              │              │
        │       cuentos / música      │
        │       + grabación WAV       │
        │                             │
        │                         ADC + FIFO
        │                           + DMA
        │                             │
        └──────────────┬──────────────┘
                       │
                      I2S
                       ↓
                   MAX98357A
                       ↓
                    PARLANTE

Obviamente todavía falta probar que todas estas cosas puedan convivir felices juntas JAJJA, pero por lo menos ahora tenemos mucho más claro qué función cumple cada componente.

Lo que definimos hoy

Siento que esta sesión fue principalmente para empezar a convertir nuestra idea en algo realmente fabricable.

Hasta ahora habíamos trabajado muchísimo en:

Qué hace el dispositivo.

Para quién es.

Cómo interactúa el niño.

Cómo interactúa el cuidador.

Qué contenidos tendrá.

Pero ahora estamos entrando en:

¿cómo hacemos que TODO ESO funcione físicamente?

Y empezamos a tomar decisiones mucho más concretas.

Por ahora tenemos:

AUDIO
↓
microSD + MAX98357A + parlante

GRABACIÓN
↓
micrófono conectable + botón

CAPTURA
↓
ADC + FIFO + DMA

PANTALLA
↓
SPI0

MICROSD
↓
SPI1

CARCASA
↓
PETG café té + lila mate

BOTONES
↓
tipo tecla

Todavía hay mucho que probar, pero siento que ahora el BOM tiene muchísimo más sentido y estamos dejando de elegir componentes solamente porque "parece que podrían servir" jejeje.

## encargos

## lectura

En estas páginas entendí más que nada que medir y representar el espacio empieza a ir mucho más allá de simplemente dibujar lo que uno ve. Me llamó la atención cómo la triangulación, la fotografía y después las ideas sobre otras dimensiones hacen que la arquitectura empiece a pensar espacios que no necesariamente se pueden ver de forma directa. Siento que acá la idea importante es que las herramientas y las matemáticas no solo sirven para registrar la realidad, sino también para imaginar otras formas de entenderla. Igual esta parte me gustó un poquito más porque se empieza a poner más rara jajaja, con todo esto de las dimensiones y cosas que no podemos percibir tan fácilmente.

“Space was described for the first time in excess of our powers of biological perception.”- pág.125

“The unaided eye was no longer the comprehensive guide it once was to reality.”- pág.126
