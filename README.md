# Catálogo Kafu Coffee Gear

Catálogo web de **kāfu · COFFEE GEAR**: productos, fichas, precios en USD y pedido por
WhatsApp. Página única (`index.html`) con fotos en `img/`.

## Estado: BORRADOR (no publicado)

Este repositorio es **privado** y GitHub Pages está **desactivado**. Mientras el estado
diga "Borrador", el catálogo no se publica en ningún lado.

Solo se publica cuando el dueño de Kafu lo aprueba de forma explícita. Al aprobarlo:

1. Cambiar el estado de este README a "Publicado" con la fecha y quitar de `index.html`
   la línea `<meta name="robots" content="noindex">` (evita que Google indexe el borrador).
2. Hacer público el repositorio (Settings → General → Change visibility). En el plan
   gratuito de GitHub, Pages necesita un repositorio público.
3. Activar Pages (Settings → Pages → Deploy from a branch → `main` / root).
4. El link queda en `https://ismaelnaranjo2007-droid.github.io/Catalogo-KAFU/`
   (o el dominio propio, si se configura).

## Cómo cambiar precios o productos

Todo está en la lista `productos`, al inicio del `<script>` de `index.html`:

- `precio: 129.99` muestra **$129,99**. `precio: null` muestra **$ —** (por confirmar).
- `ficha`: hasta 4 filas `["Dato", "Valor"]`. Lo no confirmado va como "Por confirmar".
- `img`: nombre del archivo en `img/` (foto 4:5, 900 × 1125).

## Precios confirmados

Precios en USD (2026-12-18).

| Producto | Precio |
|---|---|
| Kit de accesorios espresso (kit grande) | $69,99 |
| Estación de espresso | por confirmar |
| Estación de espresso compacta | $37,99 |
| Tamper 58 mm | $19,99 |
| Portafiltro con mango de madera | $44,99 |
| Knock box redondo | $29,99 |
| Knock box de madera | $39,99 |
| Tetera eléctrica con control de temperatura | $129,99 |
| Tetera eléctrica cuello de cisne | $64,99 |
| Tetera cuello de cisne de estufa | $44,99 |
| Dripper V60 (plástico) | $10,99 |
| Dripper tipo origami de cerámica | $39,99 |
| Server 400 ml | $11,99 |
| Cafetera Chemex de madera | 400 ml $24,99 · 600 ml $27,99 |
| Cafetera Chemex negra | 400 ml $24,99 · 600 ml $27,99 |
| Filtros para Chemex media luna (40 u.) | $7,99 |
| Filtros para Chemex cuadrados (40 u.) | $7,99 |
| Prensa francesa | $17,99 |
| Moka italiana | $34,99 |
| Taza de vidrio doble fondo | $6,99 |
| Vaso de vidrio doble fondo | $6,99 |
| Vaso de vidrio montaña | por confirmar |
| Vaso de vidrio con tapa de bambú | $11,99 |
| Frasco de vidrio para café | $14,99 |

## Pendiente antes de aprobar

- Precio de la estación de espresso y del vaso montaña.
- Confirmar si "kit de espresso grande" y "estación de espresso" son el mismo producto.
- Qué colores de Chemex vienen en 400 ml y en 600 ml.
- Nombres confirmados por el dueño (2026-12-17), salvo estación compacta, tetera de estufa,
  prensa francesa, vasos montaña y bambú, y frasco (provisionales).
- Foto del portafiltro: el mango sale del cuadro; falta una foto centrada.
- Productos por identificar: piezas blancas apiladas (foto), jarra para leche,
  alfombrilla de barra y báscula que aparecen en las fotos.
- Datos marcados "Por confirmar" en las fichas.
- Confirmar número de WhatsApp (+593 98 096 8962).
- Tiempos de envío y formas de pago.

Diseño: sistema visual "La hoja del barista" (repositorio de diseño de Kafu, `DESIGN.md`).
