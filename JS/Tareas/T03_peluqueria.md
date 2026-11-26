# Tarea 3 · Añade o quita tiempo a la cita

Amplía la ficha **Prepara tu cita**. Junto al acabado elegido, recepción necesita indicar cuánto tiempo durará el servicio. Cada cuadrado de la ficha representará un bloque de **15 minutos**.

## Enunciado

Adapta el ejemplo de la [lista dinámica de avisos](https://miguitel.github.io/LM/JS/DOM/3/index.html).

- Al pulsar **Añadir bloque**, debe aparecer un cuadrado nuevo. Al pulsar **Quitar último bloque**, debe desaparecer el último cuadrado añadido.
- Muestra la duración total y actualízala con cada cambio. Usa la función `calcularDuracion(bloques)` de la tarea 1. Si hiciste la versión original de esa tarea, define ahora la función con el mismo criterio de 15 minutos por bloque.
- Comprueba que tres cuadrados corresponden a 45 minutos, que al quitar uno quedan 30 y que con la ficha vacía se muestran 0 minutos.

Crea cada cuadrado mediante `createElement` como un elemento `<div>` y dale forma con CSS. Los cuadrados deben aparecer a medida que se pulsa el botón. Puedes consultar el [ejemplo de cuadrados de UT03](https://miguitel.github.io/LM/03/position/LM0307_position.html).

## Qué debes entregar

La ficha de cita actualizada con el HTML, el JS, el CSS y los recursos que utiliza.

**Qué se evalúa.** Crear, insertar y eliminar elementos del DOM y mantener la duración de la cita de acuerdo con el número de cuadrados visibles.
