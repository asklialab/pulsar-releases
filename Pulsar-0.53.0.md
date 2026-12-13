## Lo más destacado

- **Elige cuánta memoria dedicar a Pulsar.** En **Ajustes → Rendimiento** verás los perfiles en GB según la memoria de tu Mac. Para abrir otro agente, Pulsar tiene en cuenta lo que ya consumen la app, los agentes y sus procesos. Si se alcanza el presupuesto, los que ya están trabajando siguen abiertos.

## Nuevo

- _Rendimiento_ · **Recomendado** y **Uso extensivo** ajustan los nuevos arranques al consumo de RAM. En una Mac de 16 GB los presupuestos son 9.6 GB y 12.8 GB. El consumo puede aumentar después del arranque.
- _Rendimiento_ · Elige un **presupuesto de disco** para las compilaciones de prueba. Al revisar la limpieza puedes seleccionar las cachés más antiguas y ver cuánto espacio recuperarías antes de confirmar.

## Mejoras

- _Rendimiento_ · Cuando queda poca memoria, las compilaciones adicionales esperan su turno. La cola sigue activa incluso si eliges **Sin límites** para los agentes.
- _Agentes_ · Los agentes que prueban PulsarKit pueden compartir una compilación verificada y ejecutar sus propias pruebas por separado con `pulsar lock build --swift-batch`.

---

## Highlights

- **Choose how much memory to give Pulsar.** In **Settings → Performance**, each profile shows a budget in GB based on your Mac’s memory. When you launch an agent, Pulsar checks how much memory the app, agents and their processes already use. If you reach the budget, agents already working stay open.

## New

- _Performance_ · **Recommended** and **Heavy use** adjust new launches to RAM usage. On a Mac with 16 GB, the budgets are 9.6 GB and 12.8 GB. Usage can grow after launch.
- _Performance_ · Choose a **disk budget** for test builds. When reviewing cleanup, select the oldest caches and see how much space you could reclaim before confirming.

## Improvements

- _Performance_ · When memory runs low, additional builds wait their turn. The build queue stays active even if you select **Unlimited** for agents.
- _Agents_ · Agents testing PulsarKit can share a verified build and run their own tests separately with `pulsar lock build --swift-batch`.
