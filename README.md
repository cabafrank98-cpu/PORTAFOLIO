# Pulso: diseño web con movimiento

Sitio de portafolio de Pulso, publicado en Cloudflare (Worker `pulsoec`).

- `public/index.html`: página principal (portafolio, paquetes, mantenimiento y contacto).
- `public/onda/`: proyecto de ejemplo "Onda Premium".
- `wrangler.jsonc`: le dice a Cloudflare que publique la carpeta `public`.

Sitio estático: no necesita compilación. Cada cambio en la rama `main` se publica solo.

## Demos

- `public/restaurante/`: La Sazón de Mama Lucha (restaurante, Guayaquil).
- `public/barberia/`: Navaja Barber Club (barbería, Quito).
- `public/dental/`: Sonríe Cuenca (consultorio dental, Cuenca).

Los botones de WhatsApp de las demos llevan al número de Pulso, con un mensaje que dice qué demo vio la persona.
