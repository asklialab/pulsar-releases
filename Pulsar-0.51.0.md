## Nuevo

- _Agentes_ · Los modos de trabajo ofrecen el esfuerzo **persistente** de Codex en Astra, y cada modelo de Codex enseña solo los esfuerzos que admite.

## Mejoras

- _Agentes_ · La **guía que Pulsar da a cada agente** está reescrita en frases completas y con el motivo de cada regla. En nuestras pruebas se sigue igual de bien que la anterior, y Codex pasa a recomendar una opción cuando te pregunta.
- _Agentes_ · Con el **relevo automático**, Claude ya no compacta la conversación antes de que llegue el relevo: la compactación queda de red por encima. Si elegiste tu propia ventana de compactación en Claude, se respeta. Vale para los agentes que lances desde ahora.
- _Agentes_ · `pulsar agent help spawn` trae una plantilla de encargo y explica qué papel elige `--risk critical`. Los ayudantes de diseño y de pruebas ya no reciben dos veces el manual del navegador y del visor.

## Arreglos

- _Agentes_ · **Codex conserva tus instrucciones propias** (`developer_instructions` de tu `config.toml`) cuando lo lanzas desde Pulsar. Antes la guía de Pulsar las sustituía.
- _Agentes_ · En los paneles de Codex y Antigravity, consultar los **turnos de compilación** ya no falla: la guía remite a `pulsar system status`.

---

## New

- _Agents_ · Work modes offer Codex’s **persistent** effort on Astra, and each Codex model only shows the efforts it supports.

## Improvements

- _Agents_ · The **guidance Pulsar gives each agent** is rewritten in full sentences, with the reason behind each rule. In our tests agents follow it as well as the previous one, and Codex now recommends an option when it asks you.
- _Agents_ · With **automatic handoff**, Claude no longer compacts the conversation before the handoff happens: compaction stays above it as a safety net. If you chose your own auto-compact window in Claude, it’s respected. It applies to agents you launch from now on.
- _Agents_ · `pulsar agent help spawn` includes an assignment template and explains which role `--risk critical` picks. Design and test helpers no longer get the browser and viewer manual twice.

## Fixes

- _Agents_ · **Codex keeps your own instructions** (`developer_instructions` in your `config.toml`) when you launch it from Pulsar. Pulsar’s guidance used to replace them.
- _Agents_ · In Codex and Antigravity panes, checking the **build queue** no longer fails: the guidance points to `pulsar system status`.
