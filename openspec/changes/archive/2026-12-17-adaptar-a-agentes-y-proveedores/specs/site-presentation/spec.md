## MODIFIED Requirements

### Requirement: Acento único
La web SHALL usar el cobalto como único color principal (`#0031e6` en claro y `#5b7fff` en oscuro) para la acción principal, la marca y lo que espera la decisión del usuario. Para etiquetas y tarjetas usa una paleta pastel de cinco colores de agente: lila, naranja, verde, rosa y amarillo. Fuera de los fragmentos de la app, cada color de agente se marca con un círculo. Ningún color se usa en degradado de neón ni en cristal esmerilado.

#### Scenario: Acento acotado
- **WHEN** se revisan los usos de color en ambos temas
- **THEN** el cobalto aparece en la acción principal, la marca, los botones de la demostración y la banda de la lista de espera, los colores de agente solo en etiquetas, marcadores y tarjetas, y no hay degradados de neón ni cristal esmerilado

#### Scenario: Marcadores circulares
- **WHEN** se inspeccionan las etiquetas de agente y los marcadores de color fuera de `[data-ui]`
- **THEN** su marcador tiene `border-radius: 50%`
