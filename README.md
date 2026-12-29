# Serena Criss — wp-velas-text

Tienda-catálogo en terracota con pedido por WhatsApp (variante A). Copia fija del sitio WordPress local, publicada en GitHub Pages:
https://truvec-sitios.github.io/wp-velas-text/

Versión con pedido por WhatsApp: no hay carrito de compra ni pago. «Agregar al pedido» guarda los
productos en el navegador; la página «Carrito» muestra la lista y el total y abre WhatsApp con el
pedido ya escrito. La versión anterior, con el carrito de WooCommerce, está en
`wordpress-velas-carrito`.

## Qué funciona y qué no

GitHub Pages sólo entrega archivos; no ejecuta PHP. El pedido por WhatsApp funciona porque todo
ocurre en el navegador. El formulario de reseñas de los productos no funciona. Los precios son los
del catálogo de la clienta.

## Cómo actualizarla

El contenido se cambia en el WordPress local (repositorio `sitio-wordpress-cliente`, puerto
8081) y se vuelve a exportar desde la raíz de ese repositorio:

```bash
scripts/velas/exportar-estatico.sh http://localhost:8081 \
  https://truvec-sitios.github.io/wp-velas-text truvec-sitios/wp-velas-text/sitio
```

Después, un commit y un push a `main` en esta carpeta: el flujo
`.github/workflows/pages.yml` publica la carpeta `sitio/`.
