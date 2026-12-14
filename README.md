# laboescenico-cumpleanos

Página de cumpleaños para niños de Laboratorio Escénico: https://cumpleanos.laboescenico.com

Sitio estático (un solo HTML con su CSS adentro, sin build). Cloudflare Workers Builds publica cada push a `main` en el worker `laboescenico-cumpleanos`.

## Archivos
- `index.html`: la página, con su estilo en el `<style>` del `<head>`.
- `fotos/`: fotos en WebP. `portada` es la de arriba, `teatro` la de la tarjeta de teatro, `aerea` la de la tarjeta de danza aérea.
- `logo.webp` (logo blanco del menú), `icono.webp` (ícono de la pestaña), `og.jpg` (1200×630, la imagen al compartir el enlace).
- Fuentes DM Sans en woff2 (licencia en `OFL.txt`).

## Fotos y video
- `fotos/aerea-*`: foto de la clase de danza aérea (alumna en la tela con su profesora), en la tarjeta de danza aérea.
- `fotos/clase-teatro.mp4`: video de una clase de teatro en el escenario, sin sonido, en "Lo que se llevan". Carga solo cuando la persona llega a esa parte de la página. Cuando haya un video de un cumpleaños, se cambia este archivo y su `clase-teatro-poster.webp`.

## Búsquedas
- `robots.txt`, `sitemap.xml` y `llms.txt` (resumen para modelos de IA).
- Las preguntas de "Detalles" están en el HTML y repetidas en el bloque `ld+json` del `<head>`. Si cambia algo, cambiarlo en los dos lugares y en `llms.txt`.

## Velocidad
- `_headers`: el navegador guarda fotos y fuentes una semana. Si cambiás una foto, subila con otro nombre.
- `_headers` también marca las direcciones workers.dev como `noindex`, para que Google no las muestre como copia del sitio.
