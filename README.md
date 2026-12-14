# laboescenico-cumpleanos

Página de cumpleaños para niños de Laboratorio Escénico: https://cumpleanos.laboescenico.com

Sitio estático (un solo HTML con su CSS adentro, sin build). Cloudflare Workers Builds publica cada push a `main` en el worker `laboescenico-cumpleanos`.

## Archivos
- `index.html`: la página, con su estilo en el `<style>` del `<head>`.
- `fotos/`: fotos en WebP. `portada` es la de arriba, `teatro` la de la tarjeta de teatro, `recuerdo` la de "Lo que se llevan".
- `logo.webp` (logo blanco del menú), `icono.webp` (ícono de la pestaña), `og.jpg` (1200×630, la imagen al compartir el enlace).
- Fuentes DM Sans en woff2 (licencia en `OFL.txt`).

## Pendientes
- Foto de niñas en la tela para la tarjeta de danza aérea (se agrega como `<img>` arriba del título, igual que en la tarjeta de teatro).
- Video del primer cumpleaños, con permiso de la familia, en lugar de la foto de "Lo que se llevan".

## Búsquedas
- `robots.txt`, `sitemap.xml` y `llms.txt` (resumen para modelos de IA).
- Las preguntas de "Detalles" están en el HTML y repetidas en el bloque `ld+json` del `<head>`. Si cambia algo, cambiarlo en los dos lugares y en `llms.txt`.

## Velocidad
- `_headers`: el navegador guarda fotos y fuentes una semana. Si cambiás una foto, subila con otro nombre.
- `_headers` también marca las direcciones workers.dev como `noindex`, para que Google no las muestre como copia del sitio.
