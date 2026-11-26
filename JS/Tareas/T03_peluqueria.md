# Tarea 3 · Abre la ficha y elige el largo

Amplía el catálogo de la tarea 2. Cuando el cliente pulse la foto que está viendo, se abrirá la **ficha de ese estilo**. Allí podrá elegir el largo entre cinco niveles. Si abre el *Corte bob*, la ficha debe mostrar el nombre y la foto del bob.

**Referencia de clase.** En la presentación de la UT4, **JavaScript en la web**, la diapositiva 4 muestra la ficha completa y la 6 enseña qué ocurre al pasar del nivel 2 al 3.

![Dos vistas de la misma ficha del corte bob. Al pulsar +, el largo pasa de 2 a 3 y aparece un tercer cuadrado.](imagenes/tarea-3-largo.png)

## Qué debe hacer la ficha

1. Muestra el **nombre** y la **foto** del estilo seleccionado. Añade los botones **+** y **−**, un texto como **Largo 2 de 5** y tantos cuadrados como indique el nivel.
2. Al pulsar **+**, sube un nivel y añade un cuadrado. Al pulsar **−**, baja un nivel y elimina el último cuadrado. El largo debe mantenerse entre **1 y 5**, también al pulsar repetidamente en los extremos.
3. Cada cuadrado debe ser un `<div>` creado con `createElement` y estilizado con CSS. Genera también los cuadrados iniciales desde JavaScript. El texto y el número de cuadrados deben coincidir en todo momento.

Puedes consultar la [lista dinámica de los apuntes](https://miguitel.github.io/LM/JS/DOM/3/index.html) y el [ejemplo de cuadrados de la UT de CSS](https://miguitel.github.io/LM/03/position/LM0307_position.html).

## Qué debes entregar

Entrega el catálogo actualizado, la ficha, el JS, el CSS y las imágenes necesarias para probar el recorrido desde el catálogo.

**Qué se evalúa.** Que la ficha corresponda a la foto pulsada y que los botones creen y eliminen elementos del DOM respetando los cinco niveles.

([Enunciado del año pasado](T03_original.md))
