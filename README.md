# Numismática de México (versión estática)

Consulta de monedas de México a partir de un catálogo: se busca por denominación, material, ceca, año o iniciales de ensayador, y muestra acuñación, material, precios por condición, características e imagen. Si un dato no está en el catálogo, la página lo indica. No incluye búsqueda por foto.

## Contenido

- `index.html`: la aplicación (una sola página, sin compilar ni dependencias).
- `catalog.json`: datos extraídos del catálogo (unas 1,690 fichas).
- `img/s0.jpg` … `img/s28.jpg`: hojas con las imágenes de las monedas.

Todo usa rutas relativas, así que funciona en cualquier hosting estático y también dentro de una subcarpeta (como en GitHub Pages).

## GitHub Pages

1. Crea un repositorio y sube el contenido de esta carpeta a la raíz (`index.html` debe quedar en la raíz).
2. Settings > Pages > Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
3. En un par de minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Nota: en el plan gratuito, GitHub Pages requiere un repositorio público.

## Vercel

1. Sube la carpeta a un repositorio (puede ser privado).
2. En vercel.com: Add New > Project > importa el repositorio. No cambies nada (Framework: Other, sin build command).
3. Despliega. Si quieres limitar el acceso, activa Deployment Protection en Settings (según tu plan).

También con la línea de comandos: `npm i -g vercel`, y dentro de la carpeta `vercel --prod`.

## Probar en local

`python3 -m http.server 8000` dentro de esta carpeta y abrir http://localhost:8000. No funciona abriendo `index.html` con doble clic, porque el navegador bloquea la carga de `catalog.json` desde archivos locales.

## Aviso sobre derechos de autor

Los datos, precios e imágenes provienen del libro *North American Coins & Prices* (Krause), que tiene derechos de autor. Publicarlos en un sitio abierto es redistribuir ese contenido. GitHub Pages gratuito exige repositorio público, así que el contenido quedaría abierto; si eso es un problema, usa Vercel con el repositorio privado y la protección con contraseña, o consigue permiso de la editorial.

## Limitaciones conocidas

- Los datos se extrajeron automáticamente del PDF y pueden contener errores en fichas con formato poco común.
- Las imágenes se asociaron a cada ficha por su posición en la página; en variantes puede haber fotos compartidas o ausentes.
- El catálogo no registra grabadores; solo las iniciales de ensayador junto a cada año.
