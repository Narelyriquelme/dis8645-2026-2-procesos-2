# sesion-15b

## apuntes sesión

para el proyecto:

antecedentes y fundamentos

ahora comprar materiales

---

oficialmente:

**antecedentes y fundamentos:**
- estado del arte [máquinas similares actuales]
- referentes de diseño: interfaz, estética, funcionamiento [por ej, una web que hace algo similar a lo que quieren que haga su máquina], de TODAS LAS ÉPOCAS
- influencias teóricas
- narración: párrafo de asunto del proyecto, lo que esperan que la máquina realice, por qué y a través de qué llegarán a eso [ej: diseñar una máquina que diga saludos en distintos idiomas, porque saludar parece que es importante en todas las culturas. Esto lo haremos a través de motores que replican gestos y voces generadas por IA]
- descripción de 1 párrafo de lo que hace la máquina [la máquina se toma con las dos manos, se aprieta un botón, se escucha algo]

**técnico y de calidad**
- documentación técnica, similar a entregas anteriores
- pseudocódigo
- diagrama de flujo
- esquemático
- bill of materials
- acabado (coherencia de materiales escogidos en la fabricación con el asunto del proyecto)
- transparencia de uso de AI

- presentación ante comisión fluida (navegando readme)
- decisiones de interfaz claras
- detallar lo que se logró, y lo que mejorarían en futuras versiones

---

voy a definir a detalle la funcionalidad de los efectos con la daisy

> (todos los efectos tienen dos parámetros controlables, algunos tienen un parámetro que por ahora como somos personas muy visuales le diremos que es como una opacidad del efecto en el audio)

---

### pseudocódigo efectos

**Estado inicial**

* El audio grabado está sonando en bucle, esperando para ser editado.
* El audio se escucha a velocidad normal y sin ninguna alteración.
* El encoder parte en la primera posición y ningún efecto está guardado todavía.

**Modificar efectos**

* Para elegir un efecto se puede recorrer 9 posiciones girando el encoder, siendo la primera el estado neutro del audio sin efectos y las siguientes 8 corresponden a cada uno de los efectos.
* Cuando se entra a la posición de un efecto, este se activa y transforma el sonido que está en bucle.
* Mientras se está posicionado en ese efecto, las **dos perillas** modifican dos parámetros correspondientes a cada efecto.
* Para guardar el efecto se presiona el botón del encoder.

## encargos

encargo para mí, después de haber hecho funcionar los efectos:

revisar este referente, algo hermoso que tienes es que tiene una perilla macro que hace que todos los parámetros se muevan a la vez

https://babyaud.io/transit?srsltid=AY6E9600BQ7cHvgntmVjR_ZIw82hEfddVRJ28nGljmmwzadAFoh9Ea2e

## lectura
