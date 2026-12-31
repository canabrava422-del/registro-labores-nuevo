# RegCampo
App de registro de labores de campo (PWA) — Caña Brava.
Publicación: cada push a `main` se despliega solo en Cloudflare (Worker registro-labores-nuevo).
Cualquier otra rama (ej. `dev`) genera una versión de prueba que NO afecta a los usuarios.
Al cambiar index.html, subir también la versión en sw.js.
