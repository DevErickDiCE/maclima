# Imágenes del blog para Codex

Este documento lo lee el flujo editorial antes de publicar cada pieza: busca el slug,
y si la fila tiene fichero y ese fichero ya existe en disco, usa esa imagen con su
texto alternativo. Si no existe, la pieza sigue como hasta ahora.

## Piezas programadas hasta el 05/04/2027 (encargo del 04/12/2026)

### Reglas

- **Ruta:** `public/blog/<slug>.webp`. El artículo la enlaza en el frontmatter como
  `image: "/blog/<slug>.webp"` y el texto alternativo va en `imageAlt`. Es la convención
  de `docs/seo/guia-estilo-articulos.md` y de las portadas que ya hay
  (`precio-placas-solares-madrid-2026.webp`, `merece-la-pena-una-bateria-solar.webp`…).
- **Formato:** WebP, 1600 × 900 px (16:9), calidad 80. Es la medida de `portada` en la
  configuración del flujo para Maclima y la de las portadas publicadas.
- **Versiones adaptativas:** no hay que hacerlas. La web usa `next/image` y Next genera
  los tamaños al servirla; no existen ficheros `-640` ni `-960`.
- **Estilo:** fotografía realista, luz natural y cielo despejado, viviendas unifamiliares
  blancas con cubierta de teja de la Sierra de Madrid y de su entorno (granito, encinas,
  pinos, montañas al fondo), o el cuarto técnico de esas viviendas. Solo fotografía: sin
  iconos ni gráficos superpuestos.
- **Siempre:** sin texto legible, sin logotipos ni marcas visibles (tampoco en equipos,
  inversores, baterías, cargadores ni vehículos), sin matrículas. En estas piezas técnicas,
  sin personas ni manos.
- **Sin repetir escena** dentro del mismo clúster: cada fila cambia de lugar de la casa,
  encuadre o equipo principal respecto a las demás del mismo tema y a las portadas que ya
  hay (placas en tejado de teja con montañas, armario del contador, inversor y batería en
  pared, unidad exterior junto a la fachada con escarcha).

### Diciembre de 2026

| Fecha | Id | Fichero | Texto alternativo | Prompt | Estado |
|---|---|---|---|---|---|
| 08/12/2026 | mac-seo-2026-025 | `public/blog/placas-solares-en-invierno.webp` | Placas solares sobre una cubierta de teja con restos de nieve en los bordes y el sol bajo de invierno reflejado en los módulos, con montañas nevadas al fondo | Realistic photograph, 16:9. A white single-family house in the Sierra de Madrid on a clear winter morning: a row of solar panels on a terracotta tile roof, with thin patches of snow melting along the lower edges of the panels and on the surrounding tiles, the low winter sun reflecting on the glass. Snow-capped granite mountains and dark pine forest in the background, crisp blue sky, long shadows. No people, no hands. No readable text, no logos or brand names on panels or equipment. | pendiente |
| 15/12/2026 | mac-seo-2026-026 | `public/blog/cuanto-consume-la-aerotermia.webp` | Cuarto técnico con un módulo hidráulico blanco de aerotermia en la pared, un depósito de agua caliente y, en primer plano, un cuadro eléctrico abierto con un medidor de energía en carril | Realistic photograph, 16:9. Clean technical room of a Madrid house: a white wall-mounted heat pump hydraulic module with insulated pipes leading to a white hot water cylinder, and in the foreground an open small electrical panel with circuit breakers and a compact DIN-rail energy meter whose display shows only abstract segments, no readable numbers. Soft daylight from a small window, light grey floor. No people, no hands. No readable text, no labels, no logos or brand names. | pendiente |
| 22/12/2026 | mac-seo-2026-027 | `public/blog/aerotermia-o-pellets.webp` | Porche de una casa de piedra de la Sierra con sacos de pellets apilados a un lado y una unidad exterior de aerotermia sobre una bancada al otro, con encinas y montañas al fondo | Realistic photograph, 16:9. Covered porch of a granite stone house in the Sierra de Madrid in winter: on the left, a neat stack of plain unbranded wood pellet bags on a wooden pallet; on the right, a white air-to-water heat pump outdoor unit on a raised concrete plinth against the wall. Holm oaks, frost on the grass and snowy mountains in the background under a clear sky. No people, no hands. No readable text, no logos or brand names on bags or equipment. | pendiente |
| 29/12/2026 | mac-seo-2026-028 | `public/blog/microinversores-o-inversor-central.webp` | Vista lateral bajo una fila de placas solares en una cubierta de teja, con pequeños microinversores grises fijados al raíl de aluminio bajo cada módulo y una chimenea al lado | Realistic close-up photograph, 16:9. Low side view under the edge of a row of solar panels mounted on aluminium rails over a terracotta tile roof: small grey microinverter boxes fixed to the rail beneath each module, with neat black cables and connectors. A brick chimney next to the array casts a partial shadow over one panel. Clear blue sky and distant hills. No people, no hands. No readable text, no labels, no logos or brand names. | pendiente |

### Enero de 2027

| Fecha | Id | Fichero | Texto alternativo | Prompt | Estado |
|---|---|---|---|---|---|
| 05/01/2027 | mac-seo-2026-029 | `public/blog/aerotermia-o-aire-acondicionado.webp` | Salón luminoso con un split de aire acondicionado blanco en lo alto de la pared y, debajo de la ventana, un radiador de baja temperatura conectado a la aerotermia | Realistic interior photograph, 16:9. Bright living room of a renovated house near Madrid: a white wall-mounted split air conditioner high on one wall, and under a large window a slim white low-temperature panel radiator with its pipes, both clearly visible in the same frame. Light oak floor, linen sofa, plants, winter sunlight and a view of pine trees through the window. No people. No readable text, no logos or brand names on the units. | pendiente |
| 12/01/2027 | mac-seo-2026-030 | `public/blog/ruido-aerotermia-unidad-exterior.webp` | Unidad exterior de aerotermia sobre soportes antivibratorios en un pasillo lateral estrecho entre dos chalets, con la ventana del vecino al otro lado del muro | Realistic photograph, 16:9. Narrow gravel side passage between two white semi-detached houses near Madrid: an air-to-water heat pump outdoor unit standing on rubber anti-vibration feet on a concrete base, close to a low boundary wall, and on the other side of the wall the neighbour's bedroom window with closed shutters. Afternoon light, a few potted plants, mountains visible at the end of the passage. No people, no hands. No readable text, no logos or brand names. | pendiente |
| 19/01/2027 | mac-seo-2026-031 | `public/blog/bonificacion-ibi-placas-solares-madrid.webp` | Vista desde lo alto de una calle de casas unifamiliares de un municipio de Madrid, varias de ellas con placas solares en las cubiertas de teja | Realistic aerial-style photograph from a slightly elevated viewpoint, 16:9. A residential street in a town in the Community of Madrid with rows of white and cream single-family houses with terracotta tile roofs; several roofs have solar panel arrays of different sizes and orientations, others have none. Gardens, trees, a church tower without any legible signs in the distance, mountains on the horizon, clear winter light. No people visible, no readable text, no logos, no cars with visible number plates. | pendiente |
| 26/01/2027 | mac-seo-2026-032 | `public/blog/temperatura-agua-caliente-aerotermia.webp` | Depósito de agua caliente de acero inoxidable en un cuarto técnico, con una válvula mezcladora termostática y un termómetro de esfera sin números en la salida | Realistic close-up photograph, 16:9. In a tidy technical room of a house, a stainless steel domestic hot water cylinder with insulated copper pipes at its top connections; in the foreground a brass thermostatic mixing valve and a round dial thermometer with only tick marks and no numbers. Soft side light, white wall. No people, no hands. No readable text, no labels, no logos or brand names. | pendiente |

### Febrero de 2027

| Fecha | Id | Fichero | Texto alternativo | Prompt | Estado |
|---|---|---|---|---|---|
| 02/02/2027 | mac-seo-2026-033 | `public/blog/anadir-baterias-instalacion-solar.webp` | Garaje con un inversor solar blanco en la pared y, a su lado, una batería de módulos apilados recién colocada sobre un soporte, con los cables aún sin canaletar | Realistic photograph, 16:9. Inside the clean garage of a single-family house: a white solar inverter mounted on a light wall, and next to it a newly installed stack of grey battery modules on a floor stand, with a short run of new cables between them not yet covered by trunking, and an open cable tray. Daylight from a side window showing a garden. No people, no hands. No readable text, no labels, no logos or brand names. | pendiente |
| 09/02/2027 | mac-seo-2026-034 | `public/blog/aerotermia-hibrida.webp` | Lavadero con una caldera mural de gas blanca junto a un módulo hidráulico compacto de bomba de calor, unidos por tuberías aisladas, y una puerta abierta al patio con la unidad exterior | Realistic photograph, 16:9. Utility room of a Madrid house: a white wall-mounted gas boiler next to a compact white heat pump hydraulic module, connected by insulated pipes and valves in a neat arrangement; through an open glazed door the heat pump outdoor unit is visible on a small patio. Natural light, tiled floor. No people, no hands. No readable text, no labels, no logos or brand names. | pendiente |
| 16/02/2027 | mac-seo-2026-035 | `public/blog/cargar-coche-electrico-placas-solares.webp` | Entrada de una casa unifamiliar con un coche eléctrico aparcado y conectado a un cargador de pared, bajo una cubierta de teja con placas solares | Realistic photograph, 16:9. Driveway of a white single-family house in the Sierra de Madrid at midday: a compact electric car parked and plugged into a white wall-mounted charger under a small porch, and above it a terracotta tile roof with solar panels in full sun. The car shows no badge, no logo and no number plate (front or rear plate area empty or out of frame). Clear blue sky, granite wall, pine trees. No people. No readable text, no logos or brand names. | pendiente |
| 23/02/2027 | mac-seo-2026-036 | `public/blog/aerotermia-r290.webp` | Unidad exterior monobloc de aerotermia sobre una bancada de hormigón en un jardín, con espacio libre alrededor y separada de la ventana y del sumidero más cercanos | Realistic photograph, 16:9. A monobloc air-to-water heat pump outdoor unit standing alone on a concrete plinth on a gravel area in the garden of a white house, with generous free space around it; a ground-floor window and a floor drain are clearly several metres away. Late winter light, holm oaks and mountains in the background. No people, no hands. No readable text, no warning labels, no logos or brand names. | pendiente |

### Marzo de 2027

| Fecha | Id | Fichero | Texto alternativo | Prompt | Estado |
|---|---|---|---|---|---|
| 02/03/2027 | mac-seo-2026-037 | `public/blog/recuperador-calor-vivienda.webp` | Bajocubierta con una unidad de ventilación con recuperación de calor colgada de la pared y conductos aislados que salen hacia las estancias | Realistic photograph, 16:9. Insulated attic space under a timber roof in a renovated single-family house: a white heat recovery ventilation unit mounted on the wall, with four insulated flexible ducts and rigid round ducts running neatly along the joists towards the rooms, and a small roof window letting in soft spring daylight. Clean and finished. No people, no hands. No readable text, no labels, no logos or brand names. | pendiente |

Cuando Codex haga una imagen, cambia su estado a `hecha`. El flujo diario la usará el día de su pieza.
