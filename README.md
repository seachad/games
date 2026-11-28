# Games · GitHub Pages

Dirección principal: https://seachad.github.io/games/

La portada se publica automáticamente desde main con GitHub Actions. Se sube únicamente public/ (HTML, CSS e icono). No necesita credenciales de Cloudflare.

## Destinos

- Socarrat: https://seachad.github.io/Cocina/
- Tres palabras: https://tres-palabras.pecomac.workers.dev/
- Amigo invisible: https://amigo-invisible.pecomac.workers.dev/
- Celebrate: https://celebrate.pecomac.workers.dev/

Los tres últimos conservan su servidor y almacenamiento en Cloudflare Workers; Pages no ejecuta sus API. Cambiar de dominio puede requerir volver a entrar con el enlace o código de sesión: las preferencias del navegador son independientes por origen.

## Desarrollo

Con Node.js 22, ejecutar npm run build. Editar index.html para cambiar tarjetas. Las rutas de CSS e icono son relativas para funcionar en /games/. wrangler.toml se conserva como referencia; la publicación automática ahora utiliza Pages.

## Procedimiento común

[Procedimiento de Games](https://github.com/seachad/Cocina/blob/main/docs/CLOUDFLARE_GAMES.md). La copia local en docs corresponde al inventario anterior al alta de este repositorio.
