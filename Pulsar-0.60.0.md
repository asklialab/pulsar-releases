## Lo más destacado

- **Elige cuándo reiniciar.** Pulsar descarga las actualizaciones en segundo plano. Cuando una está lista, aparece una flecha junto a la campana de Lumbre. Pulsa la flecha para reiniciar ahora o sigue trabajando y deja que se instale al salir. Si hay trabajo en curso, Pulsar te pide confirmación una sola vez antes de reiniciar.

## A tener en cuenta

- _Actualizaciones_ · Esta versión vuelve a activar la descarga automática. Puedes consultar el estado en **Ajustes › Actualizaciones**. Guarda tu trabajo antes de reiniciar, ya que al cerrar Pulsar terminan los procesos locales.

## Mejoras

- _Rendimiento_ · Si un agente ya espera el producto que acaba de compilar otro, puede pasar antes en la cola. Cada tarea cede su lugar una sola vez y conserva su posición después de 30 segundos de espera.
- _Barra lateral_ · Los iconos de proyecto se centran y aprovechan mejor el espacio de la barra lateral y los menús. Si un logotipo es demasiado ancho para leerse, se muestra la inicial del proyecto.

## Arreglos

- _Rendimiento_ · Al ejecutar pruebas de Swift por lotes, Pulsar podía agotar el tiempo de comprobación de las dependencias y pedir otra compilación por cada filtro. Ahora los filtros compatibles pueden aprovechar la misma compilación verificada. Cada selección sigue ejecutando sus pruebas.
- _Actualizaciones_ · La tarjeta de actualización deja que la terminal reciba las teclas Intro y Esc cuando tiene el foco.

---

## Highlights

- **Choose when to restart.** Pulsar downloads updates in the background. When one is ready, an arrow appears next to the bell in Lumbre. Click it to restart now or keep working and let the update install when you quit. If work is in progress, Pulsar asks you to confirm just once before restarting.

## Good to know

- _Updates_ · This version turns automatic downloads back on. You can check the update status in **Settings › Updates**. Save your work before restarting because quitting Pulsar ends local processes.

## Improvements

- _Performance_ · An agent already waiting for a build that another agent just finished can move up the queue. Each task yields its place at most once and keeps its position after waiting 30 seconds.
- _Sidebar_ · Project icons are centered and make better use of space in the sidebar and menus. If a logo is too wide to read, Pulsar shows the project’s initial.

## Fixes

- _Performance_ · When running Swift tests in batches, Pulsar could time out while checking dependencies and request another build for each filter. Compatible filters can now use the same verified build. Each selection still runs its tests.
- _Updates_ · The update card lets the terminal receive Return and Esc while it has focus.
