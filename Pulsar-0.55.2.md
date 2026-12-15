## Mejoras

- _Rendimiento_ · Pulsar usa menos memoria temporal al leer **conversaciones largas** y evita copiar el historial completo con cada mensaje nuevo.
- _Rendimiento_ · El **medidor de recursos** y los controles de memoria de los agentes comparten las mediciones que coinciden. Pulsar también evita recorrer dos veces los mismos procesos.
- _Rendimiento_ · Cuando **Consumo** guarda datos en segundo plano, deja el cálculo de las gráficas y los totales para cuando abras el informe.

## Arreglos

- _Agentes_ · **Codex** puede mostrar una pregunta o el fin de un turno aunque justo antes se haya escrito una línea demasiado larga en la conversación.

---

## Improvements

- _Performance_ · Pulsar uses less temporary memory when reading **long conversations** and avoids copying the full history with each new message.
- _Performance_ · The **resource meter** and agent memory checks now share measurements when they run at the same time. Pulsar also avoids scanning the same process tree twice.
- _Performance_ · When **Usage** saves data in the background, it waits until you open the report to calculate charts and totals.

## Fixes

- _Agents_ · **Codex** can show a question or the end of a turn even if the previous line in the conversation was too long to read.
