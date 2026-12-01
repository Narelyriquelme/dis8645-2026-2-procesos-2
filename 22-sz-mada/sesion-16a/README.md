# sesion-16a

2026.12.01

## apuntes sesión

Ayer? Isi subió los .mp3 a nuestra carpeta de Drive, hoy en la mañana revisé la fuente de estos audios (canciones y cuentos) y descubrí que son libres de derechos de autor porque son elaborados usando IA :skull: estamos debatiendo si continuar usándolos ya que el que sean IA permite que le demos el uso que queramos, pero por esto mismo, suenan HORRIBLES; es muy fácil reconocer ese cadence que tiene la IA

Pedimos la Raspi para poder comenzar a trabajar como se debe. Emi nos dijo que había que soldar las placas; podía hacerlo ella si le traíamos el cautín, o podíamos hacerlo nosotros mismos. Decidimos hacerlo nosotros mismos, and in hindsight, fue un grave error.

Primero soldamos solo un lado de una placa para que Aarón nos confirmara que lo estábamos haciendo bien (we weren't)

![Mitad Raspi soldada](./imagenes/raspi-half.jpg)

Terminamos de soldar la placa, nuevamente le pedimos a Aarón su visto bueno i.e. :cowboy_hat_face:, lo cual nos dio

![Raspi soldada](./imagenes/raspi-soldered.jpg)

Soldamos dos placas más, una extra para nosotros y otra para otro grupo que tampoco tenía su raspi soldada. Luego de esto volvimos a la sala de taller (porque estábamos en el LID haciendo todo esto) para confirmar que soldamos las placas bien. Y bueno, Emi nos informó que NO, NO LAS SOLDAMOS BIEN. Las patitas quedaron hacia afuera (como \\_/), así que no cabrían en una protoboard. Por suerte Emi ofreció arreglar nuestro cagazo, lo cual hizo successfully yipee

![Raspi arreglada](./imagenes/raspi-fixed.jpg)

Ahora as I'm writing this, we're testing whether the screen works. Initially we were worried bc the Wokwi sim's screen had 9? pins, and this physical screen has 14; turns out that the extra 5 pins were for the touchscreen, and since we're not dealing with that, there's no need to connect those pins
