# Tarea 4 · Elige el color del pelo

Añade un selector de color a la ficha de la tarea 3. El cliente ya ha elegido el **estilo** y el **largo**. Ahora podrá escoger un tono de la lista o introducir uno propio. El resultado se verá en una **muestra de color junto a la foto**.

**Referencia de clase.** En la presentación de la UT4, **JavaScript en la web**, la diapositiva 4 muestra la ficha completa y la 7 ilustra la opción **Otro color…**.

![Ficha del corte bob con largo 3 de 5. La opción Otro color muestra un tono castaño cobrizo para rgb(120, 72, 48).](imagenes/tarea-4-color.png)

## Qué debe hacer el selector

1. Ofrece los tonos **Negro**, **Castaño** y **Rubio**. Al elegir uno, cambia el fondo de la muestra mediante **clases CSS** que aplicarás desde JavaScript con `classList`.
2. Incluye **Otro color…**. Al elegirlo, pide al usuario un color en formato `rgb(r, g, b)` y aplícalo a la misma muestra mediante un **estilo en línea desde JavaScript**. Puedes probar con `rgb(120, 72, 48)`.
3. Comprueba esta secuencia: elige **Rubio**, introduce un RGB en **Otro color…** y vuelve a elegir **Negro**. La muestra debe reflejar siempre la última elección. Durante la prueba se mantienen la foto, el estilo y el largo elegidos.

Puedes consultar el [ejemplo de cambios de aspecto de los apuntes](https://miguitel.github.io/LM/JS/DOM/4/index.html).

## Qué debes entregar

Entrega la ficha integrada en el catálogo, el JS, el CSS y los recursos locales necesarios para probar las dos formas de elegir color.

**Qué se evalúa.** Que apliques clases CSS para los tonos de la lista y un estilo en línea para el RGB, y que se pueda alternar entre ambos en la misma ficha.

([Enunciado del año pasado](T04_original.md))
