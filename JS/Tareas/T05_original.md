### Enunciado

Desarrolla un **visor interactivo tipo Google Maps simplificado**:

- Se mostrará una imagen que representa una ubicación.
- El usuario podrá moverse usando botones:
  - Adelante
  - Detrás
  - Izquierda
  - Derecha
- Cada botón cambiará la imagen mostrada según la dirección elegida.

El tema es libre:

- pueblos,
- plazas de Jumilla,
- calles,
- mapas ficticios.

### Condiciones obligatorias

- **No se permite programación orientada a objetos**.
- La lógica debe basarse en:
  - Arrays.
  - Índices.
- Cada punto del mapa debe definir:
  - imagen actual (`src`)
  - índice del punto al que se va al mover:
    - izquierda
    - derecha
    - delante
    - detrás

Ejemplo conceptual de estructura (no código obligatorio):

```
punto = [imagen, izq, der, delante, detras]
```

- La navegación debe realizarse exclusivamente mediante **eventos `click`**.
- No se permite recargar la página.

**Qué se evalúa:** Gestión de eventos, control de estado mediante índices y modificación del DOM en función de la interacción del usuario.
