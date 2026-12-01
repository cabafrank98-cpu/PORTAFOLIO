# Pulso: diseño web con movimiento

Sitio de portafolio de Pulso, publicado en Cloudflare (Worker `pulsoec`).

- `public/index.html`: página principal (portafolio, paquetes, mantenimiento y contacto).
- `public/onda/`: proyecto de ejemplo "Onda Premium".
- `wrangler.jsonc`: le dice a Cloudflare que publique la carpeta `public`.

Sitio estático: no necesita compilación. Cada cambio en la rama `main` se publica solo.
