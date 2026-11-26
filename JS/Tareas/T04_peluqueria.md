# Tarea 4 · Revisa la cita y personaliza un panel

## 1. Estados de la cita

En la ficha **Prepara tu cita**, conserva el acabado elegido y los bloques de 15 minutos. Adapta el ejemplo de [avisos con estados visuales](https://miguitel.github.io/LM/JS/DOM/4/index.html) para que el aviso y el panel que contiene los botones cambien de aspecto de forma coherente.

| Estado | Cuándo se muestra | Qué verá el usuario |
| --- | --- | --- |
| Normal | Al abrir la ficha y al editar el acabado o la duración. | Un aviso que indica que la cita está en preparación. |
| Destacado | Al pulsar **Revisar cita** con uno o más bloques. | El acabado elegido y un aviso con la duración actual de la propuesta. |
| Error | Al pulsar **Revisar cita** con cero bloques. | Un aviso que pide añadir algún bloque antes de revisar la cita. |

Aplica los estados mediante **clases CSS** y `classList`. El fondo del panel y el aspecto del aviso deben reflejar el mismo estado. Evita duplicar reglas CSS.

## 2. Color RGB

Crea una página nueva, **Personalizar aspecto**, accesible desde la ficha. Incluye un panel de muestra y un botón. Al pulsarlo, pide al usuario un color en formato `rgb(r, g, b)` y aplícalo al fondo del panel mediante un **estilo en línea desde JavaScript**.

## Qué debes entregar

La ficha actualizada, la página **Personalizar aspecto** y los archivos JS, CSS y recursos necesarios para probar ambas partes.

**Qué se evalúa.** Usar `classList` para representar los tres estados en la ficha y aplicar al panel de muestra el color introducido por el usuario.
