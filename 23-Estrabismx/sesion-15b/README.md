# sesion-15b

## apuntes sesión

### seudo-código

#### funciones generales

```cpp

// ---atributos ---

// corresponde al estado que verifica si está sonando la mezcla
bool modoReproducir = false;

// define si es posible reproducir el conjunto (mezcla)
// para ser true debe haber minimo un audiograbado
bool reproducible;

// define la duracion de la mezcla (conjuntoDeAudios)
// son 120 segundos
int duracionMezcla = 120;

// significa que cada 10s puede comenzar un audio
// 10 segundos
int duracionEntreInicios = 10;

// cuanto es lo maximo que puede durar una grabacion
// 30 segundos
int duracionGrabacionMaxima = 30;

// el numero de audios que posee la mezcla
int cantidadDeAudiosGrabados;

// define si se esta grabando sonido
bool grabando = false; 

// confirma cuando se termina la grabacion para pasar al modo editar
bool grabacionGuardada;

// cuando se comienza a grabar un audio
bool inicioGrabacion;

// determina cuando se acaba de grabar 
bool grabacionFinalizada;


// ---metodos---

// inicia la reproduccion de la mezcla
// funciona con botonReproducir
void reproducir();

// detiene la reproduccion y al reproducir nuevamente lo hace del inicio
// funciona con botonReproducir
void detener();

// comienza el proceso de grabacion
// funciona con botonGrabacion
void grabar();

// inicia la edicion audio
void editarAudio();

```

<br>

## encargos

## lectura
