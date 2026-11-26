# Tarea 5 · Cómo llegar a la peluquería

Añade a la ficha **Prepara tu cita** un enlace **Cómo llegar**. Abrirá un visor de ubicaciones tipo Google Maps simplificado para que el cliente pueda orientarse hasta la peluquería. Puedes representar calles o plazas de Jumilla, otro pueblo o un barrio inventado.

## Enunciado

- Muestra una imagen de la ubicación actual. Uno de los lugares del recorrido debe ser la peluquería.
- Permite desplazarse con cuatro botones: **Adelante**, **Detrás**, **Izquierda** y **Derecha**.
- Al pulsar un botón, la imagen mostrada debe corresponder al destino de esa dirección desde el lugar actual. Por ejemplo, ir a la derecha desde la plaza puede llevar al salón, mientras que ir a la derecha desde el aparcamiento puede llevar a la plaza.

## Condiciones

Organiza la navegación con **arrays e índices**, sin programación orientada a objetos. Cada punto debe indicar la imagen que se muestra y el índice del destino que corresponde a cada dirección. Esta es una posible organización de un punto:

```text
[imagen, izquierda, derecha, delante, detras]
```

Realiza los desplazamientos mediante eventos `click`, sin recargar la página.

## Qué debes entregar

La ficha con el acceso **Cómo llegar**, la página del visor, el JS y los recursos locales que utiliza, incluidas las imágenes del recorrido.

**Qué se evalúa.** Mantener el índice de la ubicación actual, obtener el destino elegido y actualizar la imagen desde JavaScript según el botón pulsado.
