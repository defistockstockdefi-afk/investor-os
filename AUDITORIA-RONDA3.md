# Auditoría de `index.html` y propuesta de Ronda 3

Auditoría técnica hecha sobre `main` tras la Ronda 2 (commit `1bf88a8`). No cambia código: documenta los problemas y propone la Ronda 3.

**Cómo se ha medido**
- Chromium móvil simulado a 390×844 (también 320 px y texto al 200 %), con toques sintetizados.
- axe-core 4 (WCAG 2.0/2.1/2.2 A y AA) en las 5 pestañas, con todas las tarjetas abiertas, en tema oscuro y claro, y en las 23 ventanas modales.
- Detector de impeccable y revisión del código.
- Cartera de prueba con spot, DeFi y perps.
- **No probado:** dispositivo físico, lector de pantalla real (VoiceOver/TalkBack) ni la app nativa de Android.

## Puntuación

| # | Dimensión | Nota | Hallazgo principal |
|---|-----------|------|--------------------|
| 1 | Accesibilidad | 2/4 | 26 campos sin etiqueta asociada; modales sin `role="dialog"` ni gestión del foco |
| 2 | Rendimiento | 3/4 | Sin animaciones en reposo; el autoguardado serializa todo el estado cada 1,5 s |
| 3 | Temas | 2/4 | El tema claro falla el contraste de forma sistemática (verde, rojo, amarillo y ámbar) |
| 4 | Responsive | 2/4 | Con texto al 200 % las cifras de las tarjetas se cortan y «Bitácora» desaparece del menú |
| 5 | Integridad | 3/4 | Sistema visual coherente; los avisos del detector son falsos positivos o parte del estilo |
| **Total** | | **12/20** | **Aceptable: trabajo significativo pendiente** |

## Veredicto de integridad

**Aprobado.** La app tiene un sistema propio y coherente:
- tokens de color y superficie (369 usos de `var(--…)`);
- temas por «skin»;
- serif editorial para títulos y cifras;
- tarjetas plegables uniformes en todas las pestañas.

De los 22 avisos del detector:
- **5 de contraste** en píldoras con degradado y en la tarjeta de alertas: falsos positivos. axe calcula el color real y no los marca.
- **12 de brillo de color** (`box-shadow` sin desplazamiento): son la identidad visual actual. Se mantienen.
- **1 de texto morado:** está en la demo de animaciones, que desde la Ronda 2 solo se carga con `?dev=1`.
- **1 de margen interior escaso:** en una fila vacía de la estrategia DeFi (Riesgo). Es menor y no afecta al uso.
- **3 de animación infinita:** el punto de estado del backup y los brillos del banner de logros y de las barras de progreso. Son intencionadas y respetan «reducir movimiento».

## Resumen

- **15 problemas:** P0 0 · P1 4 · P2 7 · P3 4.
- **Lo más urgente:**
  1. Con texto grande (escala de fuente de Android) los importes se cortan y se leen mal.
  2. El tema claro no llega al contraste mínimo en cifras de ganancia y pérdida.
  3. Muchos formularios no anuncian qué se escribe en cada campo.
  4. Los modales no llevan el foco dentro: con teclado o lector de pantalla se sigue en la página de detrás.

## Propuesta de Ronda 3

Todo se puede arreglar sin cambiar el aspecto actual. Los códigos siguen la convención de las rondas anteriores, con letra por área: A accesibilidad, R responsive, T temas, P rendimiento.

### P1 · Importantes (recomendado para la Ronda 3)

**R1 · Texto grande corta las cifras**
- **Dónde:** `.grid-4` y `.kpi-val` de Resumen, menú inferior (`.b-nav-btn`) y cabecera (`.btcw`).
- **Impacto:** al 200 % se ven «$11,29…» o «0.2500…», con el importe real cortado. «Bitácora» queda tapada por el botón +, y el widget de bloque se aplasta. En la app Android la escala de fuente del sistema provoca esto.
- **Norma:** WCAG 1.4.4 (cambio de tamaño del texto) y 1.4.10 (reajuste).
- **Arreglo:**
  - Que las tarjetas KPI pasen a una columna cuando el texto crece (consulta en `em` o de contenedor) y que la cifra pueda partirse en dos líneas sin cortarse.
  - Iconos sin etiqueta en el menú a partir de cierto tamaño.
  - Ocultar el widget cuando no quepa.
- **Comando:** `/impeccable adapt`.

**T1 · Contraste del tema claro**
- **Dónde:** tokens de color del tema claro (`[data-theme="light"]`).
- **Valores medidos:**
  - Amarillo `#7d7a00` sobre `#e9e8df`: 3,66:1.
  - Verde `#059669` sobre `#f5f5f4`: 3,45:1.
  - Rojo `#dc2626` sobre `#f5f5f4`: 4,42:1.
  - Ámbar `#d97706`: 3,15:1.
  - Gris de escalas `#85857a`: 3,41:1.
  - En total: 43 elementos en Resumen y 32 en Riesgo.
- **Impacto:** ganancias y pérdidas, el ticker y las insignias se leen mal con luz de día.
- **Norma:** WCAG 1.4.3 (contraste mínimo).
- **Arreglo:** oscurecer solo esos tokens en el tema claro, con el mismo tono, hasta ≥ 4,5:1. El tema oscuro no cambia.
- **Comando:** `/impeccable colorize`.

**A1 · Campos sin etiqueta asociada**
- **Dónde:** 26 controles.
  - En la página: `#gradTargetInput` (Riesgo) y `#noteCat` (Bitácora).
  - En 6 modales: `#rwCode`, `#rwName`, `#atWallet`, `#atPay` y los de Perps, Pools, Cosecha rápida, Margen libre y Bote.
- **Impacto:** el texto visible existe, pero el `<label>` no lleva `for`. El lector de pantalla anuncia «campo de edición» sin decir cuál, y tocar la etiqueta no enfoca el campo.
- **Norma:** WCAG 1.3.1 y 4.1.2.
- **Arreglo:** añadir `for` e `id` a cada `label.field-label`, y `aria-label` donde no haya etiqueta visible.
- **Comando:** `/impeccable harden`.

**A2 · Modales sin semántica ni foco**
- **Dónde:** `#modalHost` y `openModal()`.
- **Impacto:**
  - Al abrir, el foco se queda en `<body>`.
  - Con Tab se sale del modal a la página de detrás (comprobado: tras 25 Tab el foco está en el menú inferior).
  - Al cerrar, el foco no vuelve al botón que lo abrió.
  - La × no tiene nombre accesible.
  - Escape sí cierra.
- **Norma:** WCAG 2.4.3 (orden del foco) y 4.1.2.
- **Arreglo:** `role="dialog"`, `aria-modal="true"`, `aria-labelledby` con el título, foco al primer campo, foco atrapado, devolución del foco al cerrar y `aria-label="Cerrar"`.
- **Comando:** `/impeccable harden`.

### P2 · Menores

**A3 · Precios del ticker inaccesibles por teclado**
- **Dónde:** `.ticker-chip` (`<span onclick>`).
- **Impacto:** no se pueden enfocar con teclado ni los anuncia el lector de pantalla. Además miden 23 px de alto, por debajo de los 24 px de WCAG 2.5.8.
- **Arreglo:** convertirlos en `<button>` y darles ≥ 24 px de alto. El aspecto no cambia.

**A4 · Puntos de paginación de 6×6 px**
- **Dónde:** `.pg-dots button`.
- **Impacto:** objetivos minúsculos y pegados; axe los marca en todas las pestañas.
- **Norma:** WCAG 2.5.8.
- **Arreglo:** zona táctil invisible de 24 px sin cambiar el punto visible, o sacarlos del orden de tabulación, ya que la navegación tiene su propio menú.

**A5 · Avisos que no se anuncian**
- **Dónde:** `#toastBox`.
- **Impacto:** confirmaciones y errores como «No se pudo guardar en el dispositivo» no llegan al lector de pantalla.
- **Norma:** WCAG 4.1.3 (mensajes de estado).
- **Arreglo:** `role="status"` y `aria-live="polite"`, y `role="alert"` para los errores.

**A6 · Estructura de encabezados perdida**
- **Dónde:** tarjetas plegables (`foldCard`).
- **Impacto:**
  - El `h2` original se oculta y el título pasa a un `<button>`. Resumen y Retiro quedan sin ningún encabezado navegable.
  - No hay `h1` en toda la app.
- **Norma:** WCAG 1.3.1 y 2.4.6.
- **Arreglo:** envolver la barra en `<h2>` (con el botón dentro) y añadir un `h1` (puede ser «Investor OS» en la cabecera).

**R2 · Botones pequeños (pasan AA, no llegan a 44 px)**
- **Dónde y medidas:**
  - `.btn-sm`: 27–30 px de alto (Registrar compra, Exportar, Guardar entrada).
  - `.pill-btn`: 28 px.
  - Píldoras de wallet: 30 px.
  - Engranaje: 34 px.
  - Chips de caída: 36 px.
- **Arreglo:** la misma técnica de la Ronda 2. Área táctil de 44 px con márgenes negativos o pseudo-elemento, sin agrandar el botón visible.
- **Comando:** `/impeccable adapt`.

**A7 · El widget bitcoiner rota solo**
- **Dónde:** `renderBtcWidget`, en modo «auto».
- **Impacto:** cambia de contenido cada 8 s sin forma de pausarlo. Además se vuelve a pintar cada segundo.
- **Norma:** WCAG 2.2.2 (pausar, detener, ocultar).
- **Arreglo:** pausar la rotación con «reducir movimiento», al enfocarlo y al tocarlo, y pintar solo cuando cambie el valor.

**P1 · Autoguardado costoso**
- **Dónde:** `autoSaveIfChanged`.
- **Impacto:** `JSON.stringify(state)` se ejecuta cada 1,5 s y 250 ms después de cada clic, tecla o toque. Con años de historial (`tokenSnaps`, `wealthSnapshots`, notas) gasta batería y puede provocar tirones al escribir.
- **Arreglo:** marcar el estado como modificado en las funciones que lo cambian y serializar solo entonces, sin perder la red de seguridad.
- **Comando:** `/impeccable optimize`.

### P3 · Pulido

- **A8 · «Reducir movimiento» lo anula todo:** `*{animation-duration:.01ms}` elimina también el feedback útil (plegado, avisos). Mejor sustituir movimiento por fundidos en vez de anularlo.
- **A9 · Botones de icono sin `aria-label`:** los de la cabecera y el engranaje solo tienen `title`. Funciona como nombre accesible, pero `title` no se ve en táctil. Añadir `aria-label`.
- **P2 · El service worker guarda errores:** `sw.js` guarda en caché cualquier respuesta, también 404 o 500. Solo debería guardar las respuestas correctas (`r.ok`).
- **T2 · Formato de cifras (decisión tuya):** la interfaz está en español y las fechas en `es-ES`, pero los importes salen en formato EE. UU. (`$45,194.00`). Cambiarlo a `45.194,00 $` afecta a toda la app, así que no se toca sin tu visto bueno.

## Patrones de fondo

- **Etiquetas sin asociar:** el patrón `<label class="field-label">` sin `for` se repite en las plantillas de los modales. Es una sola corrección de patrón, no 26 arreglos sueltos.
- **Tema claro:** los tokens semánticos se diseñaron para fondo oscuro y el tema claro los reutiliza con poco contraste.
- **Elementos interactivos que no son botones:** el ticker y algunos `.glass-inner` usan `onclick` en `<span>` o `<div>`.

## Lo que funciona bien

- Ningún error de JavaScript en consola en todas las pestañas y modales probados.
- Sin desbordamiento horizontal ni a 320 px.
- Funciona sin conexión gracias al service worker (red primero y copia de respaldo), con el estado sin conexión de la Ronda 2.
- Ninguna animación consume recursos en reposo (0 fotogramas por segundo).
- Se tiene en cuenta «reducir movimiento».
- Deshacer al borrar, recordatorio de backup y estado vacío claro.
- `lang="es"`, todas las imágenes con `alt`, Escape cierra los modales y hay foco visible en las tarjetas plegables.

## Orden recomendado

1. **[P1] `/impeccable adapt`:** R1 (texto grande) y R2 (botones pequeños).
2. **[P1] `/impeccable colorize`:** T1 (contraste del tema claro, solo tokens).
3. **[P1] `/impeccable harden`:** A1 (etiquetas) y A2 (modales); de paso A3, A4, A5 y A6.
4. **[P2] `/impeccable optimize`:** P1 (autoguardado) y A7 (widget).
5. **[P3] `/impeccable polish`:** A8, A9 y P2; T2 solo si decides cambiar el formato de las cifras.

## Estado tras la Ronda 3

Aplicados los cuatro P1 y A3–A6. T2 queda fuera por decisión del propietario. Verificado en Chromium móvil simulado a 390×844 con axe-core en las 5 pestañas, en tema oscuro y claro, y en las 23 ventanas modales.

| Código | Resultado |
|---|---|
| R1 | Las tarjetas de cifras se quedan en dos columnas, a petición del propietario. Con letra grande, la cifra se ajusta al ancho de su tarjeta (hasta ~22 px al 200 %), las etiquetas largas se parten con guion y la insignia «Segura» baja de línea si no cabe: nada se corta ni se parte dentro de un número. El menú inferior se queda en iconos (con nombre accesible) y el widget de bloque se oculta si no cabe. A 100 % se ve igual que antes. |
| T1 | El tema claro (skin por defecto) usa verde `#036b4e`, rojo `#b91c1c`, ámbar `#a14a07`, amarillo `#666300` y gris `#66665b`: ≥ 4,5:1 en todas las superficies medidas. El chip activo del simulador pasa a texto blanco. axe: 0 fallos de contraste en tema claro. El tema oscuro no cambia. |
| A1 | 75 etiquetas asociadas a su campo con `for`, más «Meta ($)» en Riesgo. axe: 0 campos sin nombre en la página y en los 23 modales. |
| A2 | El modal tiene `role="dialog"`, `aria-modal` y título asociado. El foco entra al abrir y Tab no sale del diálogo, porque el fondo queda inerte. Al cerrar, el foco vuelve al botón de origen, y la × se llama «Cerrar». |
| A3 | Los precios del ticker son botones: se enfocan con teclado, Enter abre las métricas y el lector lee «BTC $…, % en 24 h». Miden 24 px de alto. |
| A4 | Los puntos de paginación salen del orden de foco y del árbol accesible; el menú inferior ofrece lo mismo. axe ya no los marca. |
| A5 | La zona de avisos es `role="status"` con `aria-live="polite"`; los avisos de error usan `role="alert"`. |
| A6 | `h1` «Investor OS» en la cabecera, y cada tarjeta plegable tiene su encabezado (h2/h3) con el botón dentro. Resumen pasa de 0 a 6 encabezados navegables. |

**Fuera de alcance, para una próxima ronda**
- R2 (botones de 27–30 px), A7 (rotación del widget), P1 (autoguardado) y los P3 del informe.
- Detectados por axe, no incluidos en la lista inicial:
  - La tabla de la curva de patrimonio desplazable sin foco (`scrollable-region-focusable`).
  - En tema oscuro, el rojo de la píldora de wallet activa: 3,09:1.
  - El lienzo de animaciones y el banner de logros fuera de una región (`region`, impacto moderado).
- Los skins alternativos en tema claro (Mempool, Éter, Sol, Mint, Ledger) tienen sus propios colores y no se han medido.

## Estado tras la Ronda 4

| Punto | Qué se ha hecho | Resultado medido (390×844) |
|---|---|---|
| R2 · botones pequeños | `.btn-sm`, `.pill-btn`, píldoras y subpestañas de wallet, `.period-tab-btn`, `.rk-chip` y engranaje con área táctil ampliada por pseudoelemento; el tamaño visible no cambia | Tocar 4–6 px por encima o por debajo acierta el botón; donde hay otro botón pegado se reparten el hueco |
| A7 · widget bitcoiner | Solo se repinta si cambia el contenido; en modo automático no rota con «reducir movimiento», ni con foco o ratón encima | 1 repintado en 3 s (antes 3); con «reducir movimiento» no rota en 9 s |
| P1 · autoguardado | Una comprobación por ráfaga de interacción (400 ms tras la última) y cada 4 s con la app visible; guardado inmediato al ocultar, cerrar o perder el foco | 2 serializaciones en 20 pulsaciones (antes ≈ 20) |
| A8 · reducir movimiento | Las animaciones se paran, pero las transiciones conservan fundidos y cambios de color | 0 animaciones infinitas; el feedback de color se mantiene |
| A9 · botones de icono | `aria-label` en los 8 controles de la cabecera y en el engranaje; `aria-pressed` en modo discreto | Todos con nombre accesible |
| P2 · service worker | Solo se guardan en caché respuestas `ok`; caché `investor-os-v11` | — |
| X1 · tablas desplazables | Las tablas y los cuerpos de modal que desbordan reciben `tabindex="0"`, `role="region"` y nombre; si no desbordan, nada | axe: 0 `scrollable-region-focusable` (incluido Rangos) |
| X2 · % en píldoras | El rojo y el verde de las píldoras de wallet se mezclan con la tinta de la píldora | 0 fallos de contraste en oscuro |
| X3 · lienzo y banner | `aria-hidden` en ambos; el logro se anuncia en una región `status` oculta | axe: 0 `region` |
| T3 · skins alternativos | Mismos tonos, más profundos en claro y `--text-muted` más claro en oscuro, por skin | Contraste en las 5 pestañas: de 540 fallos (503 en claro, 37 en oscuro) a 0, en los 6 skins |

axe (WCAG 2.2 AA y buenas prácticas): **0 incidencias** en las 5 pestañas, en tema claro y oscuro, y en los 23 modales. La comparación de píxeles con `main` es idéntica en el skin por defecto; en Mempool claro solo cambian los colores corregidos. T2 (formato numérico) sigue fuera por decisión del usuario.
