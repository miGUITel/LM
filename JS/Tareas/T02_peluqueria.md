# Tarea 2 · Elige el acabado de tu cita

En la web de la peluquería, el enlace **Consultar** de la tarjeta **Reserva tu cita** abrirá una ficha llamada **Prepara tu cita**. En ella, el cliente podrá recorrer cinco imágenes de acabados. La imagen que deje en pantalla será el acabado elegido.

## Enunciado

Adapta el [visor de refranes](https://miguitel.github.io/LM/JS/DOM/2/index.html) para que el botón **Siguiente** cambie la imagen mostrada. Descarga las cinco imágenes antes de trabajar sin red y guárdalas en tu proyecto.

[Corte bob](imagenes/estilo-1.jpg) · [Corte pixie](imagenes/estilo-2.jpg) · [Ondas suaves](imagenes/estilo-3.jpg) · [Rizos definidos](imagenes/estilo-4.jpg) · [Recogido bajo](imagenes/estilo-5.jpg)

- Guarda las rutas de las cinco imágenes en un **array** y usa un **índice** para saber cuál se está mostrando.
- Cambia el atributo `src` de la imagen mediante JavaScript. Selecciona el elemento con `querySelector`.
- Después de la quinta imagen, el siguiente clic debe mostrar la primera. El visor debe funcionar sin recargar la página.

## Qué debes entregar

La página desde la que se entra en la ficha, la ficha con su visor, el JS y los recursos locales necesarios para abrirlo en el navegador, incluidas las cinco imágenes.

**Qué se evalúa.** El enlace abre la ficha y el botón recorre las cinco imágenes modificando el `src` según el índice actual.
