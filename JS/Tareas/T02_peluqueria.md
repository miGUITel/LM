# Tarea 2 · Elige tu estilo

Añade un catálogo de estilos a la web de la peluquería que diseñaste en CSS. Al pulsar **Consultar**, el cliente verá una foto ampliada. Con el botón **Siguiente** podrá recorrer los cinco estilos antes de decidir cuál le interesa.

**Referencia de clase.** En la presentación de la UT4, **JavaScript en la web**, la diapositiva 4 muestra el miniproyecto completo y la 5, el visor que vas a construir.

![Visor con el corte bob ampliado, el botón Siguiente y las cinco fotos del catálogo en orden.](imagenes/tarea-2-visor.png)

## Qué debe hacer el visor

1. Descarga las cinco fotos antes de trabajar sin red y guárdalas en tu proyecto: [Corte pixie](imagenes/estilo-2.jpg), [Corte bob](imagenes/estilo-1.jpg), [Ondas suaves](imagenes/estilo-3.jpg), [Rizos definidos](imagenes/estilo-4.jpg) y [Recogido bajo](imagenes/estilo-5.jpg).
2. Guarda las rutas de las fotos en un **array**. Utiliza un **índice** para saber cuál aparece en el visor.
3. Selecciona la imagen con `querySelector`. Cada clic en **Siguiente** debe cambiar su atributo `src` y mostrar la siguiente foto sin recargar la página. Después de la quinta, vuelve a la primera.

Puedes partir del [visor de refranes de los apuntes](https://miguitel.github.io/LM/JS/DOM/2/index.html). En la tarea 3 harás que se pueda abrir la ficha al pulsar la foto.

## Qué debes entregar

Entrega la página con el enlace **Consultar**, el catálogo, los archivos JS y CSS que utilices y las cinco fotos locales.

**Qué se evalúa.** Que el enlace abra el catálogo y que el botón recorra las cinco imágenes cambiando el `src` de acuerdo con el índice.

([Enunciado del año pasado](T02_original.md))
