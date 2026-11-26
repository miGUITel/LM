# Tarea 5 · Cómo llegar a la peluquería

Añade a la **ficha del estilo elegido** un enlace **Cómo llegar**. Abrirá un visor de ubicaciones para que el cliente pueda orientarse hasta la peluquería. Puedes representar calles o plazas de Jumilla, otro pueblo o un barrio inventado.

**Referencia de clase.** En la presentación de la UT4, **JavaScript en la web**, la diapositiva 4 sitúa el enlace en la ficha y la 8 muestra un recorrido desde una plaza hasta el salón.

![Visor de ubicaciones con cuatro botones y un croquis de ejemplo. Desde la plaza, dos clics en Derecha pasan por la calle y llegan a la peluquería.](imagenes/tarea-5-como-llegar.png)

## Qué debe hacer el visor

- Muestra una imagen del lugar actual. Uno de los lugares del recorrido debe ser la peluquería.
- Permite desplazarse con cuatro botones: **Adelante**, **Detrás**, **Izquierda** y **Derecha**.
- Cada clic debe mostrar la imagen del destino que corresponde a esa dirección **desde el lugar actual**. En el croquis, **Derecha** lleva de la plaza a la calle y, desde la calle, al salón.

## Condiciones

Organiza el recorrido con **arrays e índices**, sin programación orientada a objetos. Cada punto debe guardar su imagen y el índice del destino de cada dirección. Una posible estructura es:

```text
[imagen, izquierda, derecha, delante, detras]
```

Realiza los desplazamientos mediante eventos `click`, sin recargar la página.

## Qué debes entregar

Entrega la ficha con el enlace **Cómo llegar**, la página del visor, el JS y los recursos locales que utilice, incluidas las imágenes del recorrido.

**Qué se evalúa.** Que el visor mantenga el índice de la ubicación actual, obtenga el destino según la dirección elegida y actualice la imagen en cada desplazamiento.

([Enunciado del año pasado](T05_original.md))
