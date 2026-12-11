# Skycommerce · sitio web

Sitio estático (una sola página) de Skycommerce, Gerente de Operaciones como servicio.

- `public/index.html`: la página.
- `wrangler.jsonc`: configuración para publicar en Cloudflare Workers.

Para actualizar el sitio: edita `public/index.html` en GitHub y guarda (commit). Cloudflare lo publica solo en 1 a 2 minutos.

Formulario: pega el ID de tu formulario de Formspree en la variable `FORMSPREE_ID`, al final de `public/index.html`.
