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

| Producto | Precio |
|---|---|
| Kit de accesorios espresso | por confirmar |
| Estación de espresso | por confirmar |
| Estación de espresso compacta | por confirmar |
| Tamper 58 mm | por confirmar |
| Portafiltro con mango de madera | por confirmar |
| Knock box redondo | por confirmar |
| Knock box de madera | por confirmar |
| Tetera eléctrica con control de temperatura | $129,99 |
| Tetera eléctrica cuello de cisne | $64,99 |
| Tetera cuello de cisne de estufa | por confirmar |
| Dripper V60 | por confirmar |
| Server 400 ml | por confirmar |
| Cafetera Chemex de madera | por confirmar |
| Cafetera Chemex negra | por confirmar |
| Filtros para Chemex media luna | por confirmar |
| Filtros para Chemex cuadrados | por confirmar |
| Prensa francesa | por confirmar |
| Moka italiana | por confirmar |
| Taza de vidrio doble fondo | por confirmar |
| Vaso de vidrio doble fondo | por confirmar |
| Vaso de vidrio montaña | por confirmar |
| Vaso de vidrio con tapa de bambú | por confirmar |
| Frasco de vidrio para café | por confirmar |

## Pendiente antes de aprobar

- Precios del resto de productos.
- Nombres confirmados por el dueño (2026-12-17), salvo estación compacta, tetera de estufa,
  prensa francesa, vasos montaña y bambú, y frasco (provisionales).
- Foto del portafiltro: el mango sale del cuadro; falta una foto centrada.
- Productos por identificar: piezas blancas apiladas (foto), jarra para leche,
  alfombrilla de barra y báscula que aparecen en las fotos.
- Datos marcados "Por confirmar" en las fichas.
- Confirmar número de WhatsApp (+593 98 096 8962).
- Tiempos de envío y formas de pago.

Diseño: sistema visual "La hoja del barista" (repositorio de diseño de Kafu, `DESIGN.md`).
