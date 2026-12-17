---
name: Understaffed (web)
description: Portada SaaS colorida y amable de una app de escritorio que dirige un equipo de agentes de IA; el producto se demuestra en un tablero interactivo.
colors:
  accent: "#0031e6"
  accent-hover: "#0028bd"
  on-accent: "#ffffff"
  brand: "#2f5bea"
  on-brand: "#ffffff"
  bg: "#ffffff"
  surface: "#f1f4f6"
  surface-2: "#e9ecf0"
  ink: "#0d1017"
  muted: "#5b6474"
  border: "#e3e6eb"
  field-border: "#7c8494"
  lilac: "#ecdcff"
  lilac-ink: "#b48af5"
  lilac-soft: "#f7f1ff"
  orange: "#ffe3c8"
  orange-ink: "#f6a15e"
  orange-soft: "#fff6ec"
  green: "#d3f5df"
  green-ink: "#5cc98a"
  green-soft: "#effcf3"
  pink: "#ffdcec"
  pink-ink: "#ef86b6"
  pink-soft: "#fff1f7"
  yellow: "#fff0bf"
  yellow-ink: "#efbf3f"
  yellow-soft: "#fffaea"
  stage: "#e9edff"
  accent-dark: "#5b7fff"
  accent-hover-dark: "#7895ff"
  on-accent-dark: "#0d1017"
  brand-dark: "#5b7fff"
  on-brand-dark: "#0d1017"
  bg-dark: "#0d1017"
  surface-dark: "#161a22"
  surface-2-dark: "#1f2430"
  ink-dark: "#eceef2"
  muted-dark: "#9aa3b2"
  border-dark: "#262d39"
  field-border-dark: "#6b7383"
  lilac-dark: "#3a2f55"
  lilac-ink-dark: "#c7a6ff"
  lilac-soft-dark: "#1c1926"
  orange-dark: "#4a3424"
  orange-ink-dark: "#ffb380"
  orange-soft-dark: "#211a14"
  green-dark: "#22402f"
  green-ink-dark: "#7fdca3"
  green-soft-dark: "#14211a"
  pink-dark: "#4a2738"
  pink-ink-dark: "#ff9fca"
  pink-soft-dark: "#22151c"
  yellow-dark: "#453b1e"
  yellow-ink-dark: "#ffd56b"
  yellow-soft-dark: "#211d12"
  stage-dark: "#1a2140"
  danger: "#d92d20"
  danger-dark: "#f97066"
  ui-input: "#d8dce3"
  ui-input-dark: "#303847"
  ui-chip-dark: "#2b3342"
  ui-add: "#1a7f4b"
  ui-add-dark: "#7fdca3"
  band: "#0031e6"
  on-band: "#ffffff"
  on-band-muted: "#dfe6ff"
  on-band-danger: "#ffb4ab"
  band-ink: "#0d1017"
  band-ink-hover: "#232937"
typography:
  display:
    fontFamily: "'Bricolage Grotesque Variable', 'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(2rem, 1rem + 4.15vw, 4.75rem)"
    fontWeight: 800
    lineHeight: 1.04
    letterSpacing: "0"
  headline:
    fontFamily: "'Bricolage Grotesque Variable', 'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(2rem, 1.1rem + 3.2vw, 3.75rem)"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "0"
  title:
    fontFamily: "'Bricolage Grotesque Variable', 'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(1.25rem, 1.1rem + 0.5vw, 1.5rem)"
    fontWeight: 750
    lineHeight: 1.08
    letterSpacing: "-0.01em"
  lead:
    fontFamily: "'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(1.125rem, 1rem + 0.5vw, 1.375rem)"
    fontWeight: 400
    lineHeight: 1.55
  body:
    fontFamily: "'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(1rem, 0.95rem + 0.2vw, 1.125rem)"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.55
  action:
    fontFamily: "'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 650
    lineHeight: 1.55
  ui-body:
    fontFamily: "'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.4
  ui-meta:
    fontFamily: "'Inter Variable', system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1.4
  mono:
    fontFamily: "'JetBrains Mono Variable', ui-monospace, 'Cascadia Code', Menlo, monospace"
    fontSize: "0.875em"
rounded:
  sm: "10px"
  md: "14px"
  lg: "24px"
  xl: "32px"
  ui: "6px"
  ui-tab: "8px"
  ui-column: "12px"
  pill: "999px"
spacing:
  margin: "clamp(1rem, 0.4rem + 2.4vw, 2.5rem)"
  section: "clamp(5rem, 3rem + 6vw, 9rem)"
  container: "80rem"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.pill}"
    padding: "0.75rem 1.5rem"
    height: "3rem"
  button-primary-hover:
    backgroundColor: "{colors.accent-hover}"
  button-secondary:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0.75rem 1.5rem"
    height: "3rem"
  button-secondary-hover:
    backgroundColor: "{colors.surface}"
  button-large:
    padding: "0.75rem 1.75rem"
    height: "3.0625rem"
  tag-role:
    backgroundColor: "{colors.lilac}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0.4rem 0.9rem 0.4rem 0.7rem"
  card-tone:
    backgroundColor: "{colors.lilac-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "clamp(1.5rem, 1rem + 1.5vw, 2rem)"
  window:
    backgroundColor: "{colors.bg}"
    rounded: "{rounded.lg}"
  shot-frame:
    backgroundColor: "{colors.bg}"
    rounded: "{rounded.md}"
  requirement-tile:
    backgroundColor: "{colors.bg}"
    rounded: "{rounded.md}"
    padding: "1.25rem"
  ui-button-primary:
    backgroundColor: "{colors.brand}"
    textColor: "{colors.on-brand}"
    rounded: "{rounded.ui}"
    padding: "0.5rem 1rem"
    height: "2.25rem"
  ui-field:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    rounded: "{rounded.ui}"
    padding: "0.5rem 0.75rem"
    height: "2.25rem"
---

# Design System: Understaffed (web)

## Overview

**Creative North Star: "El tablero a la vista"**

La web es la portada de un producto SaaS en la línea de Craft, Notion, Dub y monday.com: fondo blanco, mucho aire, titulares en Bricolage Grotesque, encabezados de sección alineados a la izquierda, botones en píldora y el producto enseñado a lo grande dentro de ventanas blancas redondeadas con sombra suave. No describe el producto, lo demuestra. En el hero, el tablero de la app es interactivo: la tarea #6 espera tu aprobación en Backlog y solo avanza cuando el visitante pulsa. (El contrato de dirección habla de la tarea #4; en el build la #4 está quieta en «En revisión» con «Espera tu revisión» y la tarea interactiva es la #6.)

El color es doble y está repartido con intención. El cobalto (`accent`) es la acción: botones principales, foco, selección, la banda de la lista de espera. Los cinco colores de agente (lila, naranja, verde, rosa y amarillo), en pastel, son la parte amable y colorida: etiquetas de agente en forma de píldora con su círculo de color, y tarjetas de fondo suave. El marcador de color es un círculo en toda la web de marketing. El cuadrado queda para la marca (siete puestos en U: seis círculos son personas y el cuadrado es el agente) y para los fragmentos de la app.

Hay dos lenguajes en la página. Fuera de los fragmentos de interfaz rige el lenguaje de marketing: esquinas de 14 a 24 px, botones grandes en píldora, colores de agente y marcadores circulares. Dentro de los fragmentos marcados con `data-ui` rigen las convenciones de la app: su cobalto propio (`brand`), radios pequeños (6 a 12 px), bordes de 1 px, sus textos reales y sus datos de demostración (proyecto storefront). La densidad general es baja y la página sigue completa sin JavaScript.

**Key Characteristics:**
- Hero centrado con titular en dos líneas, frase gris, dos botones y la ventana de la app debajo, casi a todo el ancho y apoyada en una franja pastel (`stage`) que cruza la página de lado a lado.
- Cobalto para la acción; cinco colores de agente para etiquetas y tarjetas.
- El círculo de color como marcador: en la etiqueta, antes del título de tarjeta, en las viñetas y en los pies de figura. El cuadrado solo vive en la marca y dentro de `data-ui`.
- Titulares en Bricolage Grotesque y texto en Inter.
- Capturas reales de la app, en el idioma y el tema de la página.
- Tema claro y oscuro por `prefers-color-scheme`, sin conmutador.
- Las entradas y la demostración solo mejoran una página que ya está completa.

## Colors

Fondo blanco y tinta casi negra, un cobalto intenso para la acción y cinco colores de agente en pastel, cada uno con su tono, su tinta y su suave. Cada valor oscuro está en la clave `*-dark` del frontmatter; el tema cambia solo con `prefers-color-scheme`.

### Primary
- **Cobalto de acción** (`accent`): botón principal, contorno de foco (3 px, separado 3 px), selección de texto al 22 % y cursor de los campos. También el cuadrado de la marca en `Mark` y el círculo del pie «Espera tu decisión» en Estado. Al pasar el ratón se oscurece a `accent-hover`. En oscuro se aclara para mantener contraste y el texto sobre él pasa a tinta.
- **Cobalto de la app** (`brand`): solo dentro de los fragmentos `data-ui`. Pinta las píldoras de estado («Espera tu aprobación»), los botones principales de la app, el interruptor activo, el borde de la tarjeta que espera aprobación y el cuadrado de cada agente en las tarjetas del tablero. En claro es distinto del cobalto de acción; en oscuro los dos valen lo mismo.

### Secondary
- **Los cinco colores de agente**, cada uno en tres tonos:
  - **Tono** (`lilac`, `orange`, `green`, `pink`, `yellow`): el fondo de la etiqueta de agente.
  - **Tinta** (`*-ink`): un tono medio pastel, no saturado, que rellena el círculo de la etiqueta, el que va antes de un título y la viñeta. Solo pinta marcadores, nunca texto.
  - **Suave** (`*-soft`): el fondo de una tarjeta de color.
  - Se aplican siempre por la clase de tono (`tone-lilac`, etc.), que define `--tone`, `--tone-ink` y `--tone-soft` a la vez.
  - El reparto que usa el build: Backend lila, QA verde, Tester amarillo, Frontend naranja, Full-stack rosa.

### Neutral
- **Blanco papel** (`bg`): fondo de página, de ventanas, de marcos de captura y de las fichas de requisitos.
- **Gris niebla** (`surface`): fondo de la sección Estado y del botón secundario al pasar el ratón.
- **Gris niebla profundo** (`surface-2`): hueco de una captura que falta.
- **Escenario** (`stage`): un azul pastel muy claro. Es la franja de lado a lado sobre la que se apoya la demostración del hero; en oscuro pasa a un azul noche.
- **Tinta** (`ink`): texto, titulares y el texto de las etiquetas de agente.
- **Gris pizarra** (`muted`): frases de entrada, textos de tarjeta, enlaces de navegación y pies.
- **Línea** (`border`): borde de ventanas y fichas, separadores de lista, línea inferior de la cabecera y separador del pie. El contorno del botón secundario y del botón del menú va en `field-border`, a 1,5 px por dentro, para que se vea.
- **Línea de campo** (`field-border`): bordes de campos y botones dentro de `data-ui`, y el interruptor apagado.

### Banda de la lista de espera
- **Banda** (`band`, `on-band`, `on-band-muted`, `on-band-danger`, `band-ink`, `band-ink-hover`): la banda es cobalto en los dos temas, así que tiene sus propios colores y no cambia en oscuro. El texto secundario va en `on-band-muted`, el contorno de error del campo en `on-band-danger` y el botón de envío en `band-ink`.

### Named Rules
**La regla de las dos voces.** El cobalto de acción pide algo al visitante; los colores de agente nombran o agrupan. Un color de agente nunca es un botón, y el cobalto nunca es el fondo de una tarjeta de contenido.

**La regla del cobalto propio.** Dentro de `data-ui` el azul es `brand`, nunca `accent`. Así un fragmento de la app se ve igual que en la app.

**La regla del trío.** Un color de agente nunca se usa suelto: tono, tinta y suave van juntos por su clase `tone-*`.

## Typography

**Display Font:** Bricolage Grotesque Variable (con Inter Variable, system-ui, -apple-system y Segoe UI), autoalojada desde `@fontsource-variable/bricolage-grotesque/opsz.css` con su eje de tamaño óptico y precargada en `Base.astro`
**Body Font:** Inter Variable (con system-ui, -apple-system y Segoe UI)
**Label/Mono Font:** JetBrains Mono Variable (con ui-monospace, Cascadia Code y Menlo), solo para rutas, comandos y código

**Character:** una grotesca con carácter para los titulares, en 750 y 800 y con muy poco tracking (de 0 a -0.02em), sobre Inter en 400 o 500 para el texto. El eje de tamaño óptico se ajusta solo (no se fija `font-variation-settings`), así que el h1 grande y el título de tarjeta usan cortes distintos de la misma familia.

### Hierarchy
- **Display** (Bricolage 800, `clamp(2rem, 1rem + 4.15vw, 4.75rem)`, interlineado 1.04, tracking 0): solo el h1 del hero, en dos líneas forzadas.
- **Headline** (Bricolage 800, `clamp(2rem, 1.1rem + 3.2vw, 3.75rem)`, 1.08, tracking 0): el h2 de cada sección. En la banda de la lista de espera baja a 750 con -0.01em.
- **Title** (750, `clamp(1.25rem, 1.1rem + 0.5vw, 1.5rem)`): en Bricolage, el h3 de las tarjetas de Cómo funciona y LocalFirst (-0.01em, heredado de la regla base) y los pies de Estado (-0.02em). El nombre de cada ficha de requisitos es también un h3 en Bricolage 750 con -0.01em.
- **Lead** (400, `clamp(1.125rem, 1rem + 0.5vw, 1.375rem)`): la frase gris bajo el h1 (hasta 40rem) y junto a cada h2 (hasta 34rem).
- **Body** (400, `clamp(1rem, 0.95rem + 0.2vw, 1.125rem)`, 1.55): texto corrido.
- **Label** (500, 0.875rem): leyendas, textos secundarios y todo el interior de `data-ui`.
- **UI body / UI meta** (0.8125rem / 0.75rem): solo dentro de la demostración del tablero, como en la app, con números tabulares; el bloque de código de «Cómo funciona» usa también 0.8125rem.
- **Action** (650, 1.1875rem, `--step-action`): el texto de los botones grandes (`.button.large`) del hero y de la lista de espera, como en el comp.

La regla base de h1, h2 y h3 es Bricolage 700 con -0.01em, pero cada titular de marketing la sobrescribe con su peso. Dentro de `data-ui` los titulares vuelven a Inter. Todos los titulares llevan `text-wrap: balance` y los párrafos `text-wrap: pretty`. Los botones de marketing van en 650; los enlaces de navegación en 500 y gris.

### Named Rules
**La regla de las dos familias.** Bricolage Grotesque es solo para los titulares de marketing (h1, h2, h3 y los pies de Estado). El texto, los botones, la navegación y todo lo que hay dentro de `data-ui` van en Inter.

**La regla del peso.** Los titulares de marketing van en 750 u 800 y nunca bajan de 750. Los títulos dentro de `data-ui` usan los pesos de la app (600 y 650), no los de la web.

**La regla de la monoespaciada.** JetBrains Mono solo aparece en rutas, comandos y código, nunca como tono decorativo.

## Layout

- **Contenedor:** una sola columna centrada de hasta `container`, con márgenes laterales fluidos (`margin`). La cabecera y la franja del hero son las excepciones: van a todo el ancho de la ventana. Cada sección respira `section` arriba y abajo. Requisitos y la lista de espera solo llevan el relleno inferior, porque siguen a una sección con aire propio.
- **Encabezado de sección:** alineado a la izquierda, con el h2 y la frase gris (hasta 34rem) separados 1rem. Desde 64rem es una rejilla de dos columnas (`1.25fr` y `1fr`, separadas 4rem): el h2 a la izquierda y la frase a la derecha, alineados por abajo. Solo el hero y la banda de la lista de espera van centrados.
- **Rejillas:** el contenido arranca `clamp(2.5rem, 1.5rem + 3vw, 4rem)` por debajo del encabezado. Las rejillas de tarjetas separan sus elementos 1.25rem.
  - En móvil todo va en una columna.
  - Desde 64rem, Cómo funciona y LocalFirst pasan a tres columnas iguales.
  - Desde 64rem, Agentes reparte `1fr` y `27rem`, separados 3.5rem, entre la lista de plantillas y el diálogo de añadir. Cada plantilla es una fila con el nombre en una columna de 15rem y el arranque de sus instrucciones al lado; por debajo, uno sobre otro.
  - Estado son tres filas: la lista «Espera tu decisión», la franja «En marcha» y la franja «Coste por agente». Desde 64rem cada fila reparte `1.45fr` y `1fr` entre el recorte y su pie, centrado en vertical; por debajo, el pie va bajo el recorte. En pantallas de menos de 40rem un recorte no se encoge hasta dejar de leerse: conserva un ancho mínimo (34rem la lista y 37rem las franjas), su marco se desplaza de lado y su borde derecho se desvanece para decir que sigue.
  - Requisitos usa dos columnas. Desde 60rem son dos filas: los cuatro CLI y, debajo, Git, OpenSpec y los sistemas. Una nota al pie dice qué no está comprobado.
  - Bajo las plantillas de Agentes, dos notas cortas (el agente por defecto y las instrucciones del proyecto) en dos columnas desde 40rem. En el diálogo, los proveedores van en dos columnas para que quepa en la pantalla.
- **Hero:** el titular, la frase y los botones van centrados. Las cinco etiquetas de agente forman una fila bajo los botones; desde 72rem flotan alrededor del titular, tres a la izquierda y dos a la derecha, giradas entre -9° y 3°. El bloque arranca `clamp(3rem, 1.5rem + 5vw, 7rem)` por debajo de la cabecera. La pista de la demo va `clamp(3.5rem, 2rem + 5vw, 7.5rem)` por debajo de los botones y la ventana del tablero 1.25rem bajo ella. El aire del hero manda sobre meter las acciones de la tarea en el primer pliegue: de eso se ocupan la pista y «Probar la demo». La ventana va a todo el ancho del contenedor, sobre una franja `stage` que empieza `clamp(5rem, 3rem + 8vw, 12rem)` por debajo del borde superior de la demo, llega de lado a lado de la ventana del navegador y deja 2 a 3rem de franja bajo la ventana. El hero recorta lo que sobresale con `overflow: hidden`, así que no hay desplazamiento lateral.
- **Demo del tablero:**
  - La barra lateral aparece desde 60rem.
  - La altura es fija: 25rem en móvil y 28rem desde 60rem.
  - Desde 72rem se ven las cinco columnas; por debajo, la pista se desplaza para seguir a la tarea.
- **Cabecera:** a todo el ancho de la ventana, sin contenedor, con `margin` como relleno lateral. Queda fija arriba (`position: sticky`) sobre fondo `bg`, con una línea inferior de 1 px en `border`. Desde 64rem, una rejilla `1fr auto 1fr` con la marca, los cuatro enlaces centrados, English y «Pedir acceso». Por debajo quedan la marca, «Pedir acceso» y el botón del menú de secciones, que despliega los cuatro enlaces y el idioma.
- **Ancho mínimo:** la página se lee desde 360 px. Por debajo de 30rem, los botones del hero ocupan todo el ancho.

## Elevation & Depth

Es un sistema híbrido. Las superficies de contenido (las tarjetas de color y la franja `stage`) son planas y se separan por su fondo suave. Las piezas que enseñan el producto (ventanas, marcos de captura y fichas) flotan sobre sombras grandes, difusas y de poca opacidad. En oscuro las sombras se vuelven más densas y pasan a negro puro (los valores están en el sidecar).

### Shadow Vocabulary
- **Sombra de ventana** (`--shadow-lg`): la ventana del tablero en el hero, el diálogo de añadir un agente, los recortes de Estado y el panel del menú de secciones. Es la que dice «esto es la app». La tarea que espera decisión en la demo es la excepción a las sombras negras del tema oscuro: su sombra va en `brand` en los dos temas.
- **Sombra de marco** (`--shadow-sm`): marcos de captura dentro de una tarjeta de color y fichas de requisitos.

### Named Rules
**La regla de la tarjeta plana.** Una tarjeta de color nunca lleva sombra; la sombra es para lo que enseña la app.

## Shapes

- **Esquinas:** amables y redondeadas, en tres pasos.
  - `rounded.sm` para el enlace de saltar al contenido.
  - `rounded.md` para marcos de captura y fichas.
  - `rounded.lg` para tarjetas de color y ventanas.
  - Las etiquetas de agente, los botones de marketing, el campo y el botón de la lista de espera son píldoras completas (`rounded.pill`).
  - La banda de la lista de espera es la única pieza con 32 px (`rounded.xl`, `--radius-xl`).
- **Dentro de `data-ui`:** radios de la app. 6 px en campos y botones, 8 px en pestañas y en el elemento activo de la barra lateral, 10 px en las tarjetas del tablero y 12 px en sus columnas. Los bordes son de 1 px.
- **El círculo de color:** el marcador de la web de marketing. Mide 0.7em en la etiqueta, 0.6em antes de un título de tarjeta o un pie de Estado y 0.5em como viñeta.
- **El cuadrado:** sin redondeo, siempre, y solo en dos sitios: el cuadrado de la marca en `Mark` y el agente de cada tarjeta dentro de `data-ui` (0.7rem en `brand`).
- **Recortes:** las ventanas y los marcos recortan su contenido (`overflow: hidden`), así que la captura hereda la esquina del marco.

## Components

### Buttons
Los botones son grandes píldoras firmes, y se hunden un poco al pulsarlos.
- **Shape:** píldora completa (`rounded.pill`), altura mínima de 3rem.
- **Primary:** fondo cobalto de acción, texto `on-accent`, peso 650.
- **Hover / Focus:** con puntero fino, el fondo pasa a `accent-hover` en 180 ms. Al pulsar baja a `scale(0.97)` en 140 ms con `--ease-out`. El foco es el contorno global de cobalto de 3 px.
- **Secondary:** fondo `bg` y texto `ink`, con un contorno interior de 1,5 px en `field-border`. Al pasar el ratón el fondo pasa a `surface`.
- **Large:** en el hero, 3.0625rem de alto, 1.75rem de relleno lateral y 1.1875rem de letra. En la cabecera, el botón (también píldora) baja a 2.75rem.

### Chips (etiquetas de agente)
- **Style:** píldora del color de agente en pastel (`--tone`) con texto en tinta, peso 700, y un círculo de 0.7em en `--tone-ink` delante.
- **Uso:** nombran un agente. Flotan giradas en el hero y en la banda de la lista de espera (con `aria-hidden`, porque son decoración) y van rectas en la lista de plantillas de Agentes, donde la plantilla que enseña el diálogo lleva el fondo suave de su color y su texto va entre comillas, en gris, porque son instrucciones del agente.

### Cards / Containers
- **Tarjeta de color:** esquina `rounded.lg`, fondo `--tone-soft`, plana, relleno `clamp(1.5rem, 1rem + 1.5vw, 2rem)`. El título es un h3 en Bricolage precedido del círculo de 0.6em en `--tone-ink`, no de una etiqueta. Las tarjetas de LocalFirst siguen el mismo patrón que las de Cómo funciona: h3 con su círculo, una línea gris en 500 debajo y viñetas circulares de 0.5em. La imagen se ancla al pie con `margin-top: auto`, para que todas las tarjetas de una fila alineen sus capturas.
- **Ventana:** borde de 1 px en `border`, esquina `rounded.lg`, fondo `bg` y sombra de ventana. Contiene la demo, el diálogo de añadir un agente y los recortes de Estado.
- **Marco de captura:** esquina `rounded.md`, fondo `bg` y sombra de marco. Su proporción es la del recorte: 16:10 en Cómo funciona, 4:3 en LocalFirst y la natural en los recortes de Estado (1220:844 la lista, 1190:84 la franja «En marcha» y 1159:186 la del coste).
- **Ficha de requisito:** borde de 1 px, esquina `rounded.md`, sombra de marco y texto centrado (título y una línea gris). El título enlaza a la página de la herramienta cuando la hay, con un subrayado de 2 px en `field-border` que pasa a `accent` al pasar el ratón.
- **Banda de la lista de espera:** cobalto fijo en los dos temas (`band`), texto blanco, contenido centrado, esquina de 32 px y cuatro etiquetas de agente en las esquinas desde 64rem, con sus colores claros también en el tema oscuro.

### Inputs / Fields
- **Marketing (lista de espera):** campo blanco sin borde, de 3.5rem de alto y en píldora (`rounded.pill`). El foco es un contorno blanco de 3 px. El botón de envío, también en píldora y de 3.5rem, es tinta sobre la banda. Solo se deshabilita mientras envía: dice «Enviando…», pasa a tinta al 35 % con texto `on-band-muted` y conserva su ancho. El error va con texto bajo el campo, en `on-band-danger` y 600, y el campo lleva un contorno de 3 px del mismo color solo cuando el problema es lo escrito; en una columna, el error queda entre el campo y el botón. Al apuntarse, el título y la frase de la banda pasan a ser la confirmación, que repite la dirección apuntada, y el formulario deja su sitio a «Usar otro email», un botón con aspecto de enlace que lo devuelve, y a «Volver a la demo». Desde 40rem la banda conserva su alto y la confirmación se centra en él; por debajo, encoge. Mientras envía, el botón no se deshabilita de verdad (`aria-disabled`) para conservar el foco. Los enlaces de la banda van en blanco y subrayados, con foco de contorno blanco.
- **Dentro de `data-ui`:**
  - Los campos llevan borde de 1 px en `field-border` y esquina `rounded.ui`, con 2.25rem de alto y letra de 0.875rem.
  - El interruptor es una píldora de 2.25 × 1.25rem que pasa a `brand` al activarse.
  - El diálogo de añadir de Agentes es un fragmento de la app hecho en HTML (`role="group"` con nombre), no un formulario: sus campos, su interruptor y sus botones del pie se dibujan, van al 45 % de opacidad y no se pueden usar. Las instrucciones se leen enteras en un campo de hasta 10.5rem que se desplaza y recibe el foco del teclado. Lo que sí se usa es la lista de plantillas de al lado: cada fila lleva una flecha al final y un botón que la cubre entera y cambia el título, el nombre, las instrucciones y el contador del diálogo. Sin JavaScript esos botones no aparecen y el diálogo enseña la plantilla Desarrollador backend.

### Navigation
- **Cabecera:** a todo el ancho, con la marca (`Mark` más la palabra en Inter 750 y -0.03em), enlaces grises en 500 que pasan a tinta al pasar el ratón, el enlace de idioma y el botón en píldora «Pedir acceso». Por debajo de 64rem, los enlaces y el idioma pasan al menú de secciones: un botón redondo de 2.75rem con contorno de 1,5 px en `field-border` y un panel con borde, esquina `rounded.md` y sombra de ventana, cuyos enlaces miden 2.75rem de alto. Se cierra al elegir, con Escape o al tocar fuera. El enlace de la sección que se está leyendo pasa a tinta (`aria-current`).
- **Pie:** separado por una línea en `border` y con letra pequeña. Lleva tres columnas desde 48rem: la marca con su frase, la lista de producto y el idioma.

### Demo del tablero (componente propio)
Es la ventana de la app con el tablero de storefront, construida en HTML dentro de `data-ui`. Tiene su paleta local (`--ui-*`), que imita la de la app en los dos temas.
- **Estado inicial:** la tarea #6 espera aprobación en Backlog, con el borde y la sombra en `brand`, y sus acciones («Aprobar spec» y «Pedir cambios») están en la propia tarjeta. La #4 está quieta en «En revisión» con «Espera tu revisión».
- **Recorrido:** cada acción mueve la tarea por las columnas con una transición de 650 ms en `--ease-in-out` y una entrada de 520 ms.
- **Accesibilidad:** un texto de ayuda bajo la ventana cambia en cada paso, y una región `aria-live` lo anuncia.
- **Sin JavaScript:** se ocultan los botones y se muestran los pasos escritos.
- **Lo que se aprueba:** la tarjeta de la tarea enseña qué se decide. En Backlog, los títulos de los criterios de aceptación de su spec y la línea de validación de OpenSpec; en revisión, la lista «Código» con los archivos cambiados (ruta en monoespaciada, líneas añadidas en `ui-add` y quitadas en `danger`) y el último mensaje del agente. Las acciones van justo bajo los datos de la tarea y lo que se decide, debajo, para que ningún estado las saque de la ventana. «Pedir cambios» y «Devolver» dejan su consecuencia en una nota sobre `--ui-chip` que ocupa el sitio de los criterios o de los archivos; con «Pedir cambios» la tarea pasa unos segundos por «Especificando» y vuelve a esperar aprobación.
- **Pistas:** el texto sobre la ventana (600, centrado, hasta 40rem) dice qué toca hacer en cada paso, no la regla del tablero. Empieza con «Pruébalo», porque es lo que avisa de que el tablero se pulsa.
- **La tarea que pide decisión:** además del borde y la sombra en `brand` lleva un aro de 1 px en `brand`.
- **Al terminar:** con la tarea en Hecho, bajo la ventana aparece el botón «Pedir acceso», que lleva a la lista de espera y recibe el foco.
- **«Probar la demo»:** la acción secundaria del hero, y el enlace «Volver a la demo» tras apuntarse, llevan la ventana a la vista y ponen el foco en la acción que toca.
- **Con el dedo:** las acciones de la tarea miden 2.75rem de alto (`pointer: coarse`).

### Captura (`Shot`)
Es una captura real de la app en `src/assets/{nombre}-{idioma}-{tema}.png`, servida como `<picture>` que elige el tema del sistema. El navegador solo descarga la variante que corresponde.
- **Recortes de afirmación:** son recortes rasterizados de las capturas completas, en las cuatro variantes, y no un zoom con CSS: `aprobacion-spec`, `revision-diff`, `estado-decision`, `estado-en-marcha`, `estado-coste`, `tablero-sin-cuenta`, `sincronizacion-ordenadores` y `colaboracion-equipo`.
- **Borde derecho:** en las tarjetas de Cómo funciona y LocalFirst, y en los recortes de Estado por debajo de 40rem, el recorte se desvanece hacia la derecha en vez de cortar una palabra. En Estado, además, una línea pequeña dice que la imagen se desliza.
- **Escala:** los recortes de las tarjetas de Cómo funciona y LocalFirst miden 700 px de ancho (350 px de la app), para que su texto se lea a unos 12 px en una tarjeta de tres en fila.
- **Si falta una variante:** queda un hueco en `surface-2` con el nombre del archivo pendiente.

### Entradas
- **Secciones:** las piezas con `data-reveal` suben 20 px y aparecen en 600 y 800 ms con `--ease-out`, escalonadas 80 ms por índice, cuando entran en pantalla.
- **Hero:** el titular, la frase y los botones suben de forma escalonada (0, 90 y 180 ms), sin fundido: se ven desde el primer momento. Después, las etiquetas aparecen una a una.
- **Seguridad:** las entradas solo existen con la clase `js` y sin movimiento reducido. El script en línea añade `js` y la quita a los 3 s si `window.__landingReady` no aparece, así que nunca ocultan contenido.

## Do's and Don'ts

### Do:
- **Do** pon la acción principal en una píldora de cobalto de acción (`accent`) y las secundarias en píldora con el contorno interior de 2 px.
- **Do** aplica los colores de agente con su clase `tone-*`, que define tono, tinta y suave a la vez.
- **Do** marca con el círculo de color: dentro de la píldora para nombrar un agente, y delante del título o como viñeta en una tarjeta.
- **Do** enseña el producto con capturas reales en el idioma y el tema de la página, a través de `Shot`. Si una afirmación necesita un detalle, recorta la captura completa en las cuatro variantes y ajusta el marco a la proporción del recorte.
- **Do** marca con `data-ui` todo fragmento que imite la app y usa dentro sus convenciones: `brand`, radios de 6 a 12 px, bordes de 1 px y sus textos y datos reales.
- **Do** haz que cada mejora con JavaScript dependa de la clase `js`, con respaldo escrito y respeto a `prefers-reduced-motion`.
- **Do** alinea los encabezados de sección a la izquierda, con la frase a la derecha del h2 desde 64rem, y mantén los h2 en Bricolage 800. Centra solo el hero y la banda de la lista de espera.
- **Do** usa Bricolage Grotesque (`--font-display`) para los titulares de marketing e Inter para todo lo demás.

### Don't:
- **Don't** pintes con `accent` fondos, bordes o píldoras dentro de un fragmento `data-ui`, ni uses `brand` fuera de él; el contorno de foco global es la única excepción.
- **Don't** amplíes una captura con CSS para destacar un detalle; usa un recorte rasterizado.
- **Don't** pongas sombra a una tarjeta de color; la sombra es de las ventanas, los marcos y las fichas.
- **Don't** uses cuadrados como marcador fuera de `data-ui`, ni cambies el marcador por un icono. Tampoco redondees el cuadrado de la marca ni el del agente dentro de `data-ui`.
- **Don't** uses Bricolage dentro de un fragmento `data-ui`; la app titula en Inter.
- **Don't** pongas una píldora de color sobre el título de una tarjeta a modo de antetítulo; en las tarjetas, el color va en el círculo del h3.
- **Don't** escondas contenido a la espera de un script: sin JavaScript la página tiene que estar completa.
- **Don't** inventes datos de demostración; los de la app son el proyecto storefront, el grupo «Tienda online» y las cuentas @example.com.
