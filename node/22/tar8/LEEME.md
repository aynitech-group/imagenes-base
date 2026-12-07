# npm con tar 8 (7-dic-2026)

npm 12.2.3 lleva `tar@7.5.22`, directo y a través de `pacote`, `node-gyp` y `libnpmdiff`. tar 8.0.0 a 8.1.1
corrige unas 30 vulnerabilidades que no tienen arreglo en la línea 7 (solo una se corrigió en 7.5.24). tar 8 es una
API nueva: sin streams de Node ni callbacks, `list` y `extract` reciben `input` y `create` devuelve un web
`ReadableStream`. Por eso no basta con cambiar el paquete: con tar 8 y el código de npm sin tocar, `npm ci` termina
con código 1 sin decir nada, `npm pack` falla con `tar.c(...).on is not a function`, y aun así un escáner da 0.

La receta aplica al npm oficial los cambios de código de la migración a tar 8 preparada para npm, sin publicar
todavía (https://github.com/npm/cli/issues/10404), y pone tar 8 desde el registro:

| Parche | Paquete dentro de npm | Origen (commit fijado) |
|---|---|---|
| `pacote.patch` | `pacote` (lib/dir.js, lib/fetcher.js, lib/util/tar-create-options.js) | npm/pacote#549, `fabenejr/pacote@bae6bcb549` |
| `node-gyp.patch` | `node-gyp` (lib/install.js) | nodejs/node-gyp#3396, `petervdv/node-gyp@d2ba4e579a` (con la corrección del `AbortError` de cabeceras que llegan tarde) |
| `npm.patch` | `npm` (lib/utils/tar.js, lib/commands/stage/download.js) | rama `fabenejr/cli` `deps/tar-8@6684a755bf` |
| `libnpmdiff.patch` | `libnpmdiff` (lib/tarball.js, lib/untar.js) | la misma rama de npm/cli, `workspaces/libnpmdiff` |

Solo van las partes de `lib/` de cada PR (sin pruebas ni package.json: los rangos de `tar` se ponen aparte). Los
parches se guardan aquí, revisados; al construir no se baja nada de esos forks. Se aplican con `patch -F0`: si npm
cambia y alguno ya no aplica exacto, la construcción falla y no se publica (la dorada anterior sigue).

Cuándo quitar esto: cuando npm publique una versión que traiga tar 8, el paso se salta solo (la receta lo avisa en el
log). Entonces se borra esta carpeta y el paso de la receta.

Validado antes de publicar (ARGOS, 7-dic-2026), contra la dorada anterior: `npm ci` de los proyectos de Monitor
(Core, Portal y messenger, este con una dependencia de git) con el mismo árbol de `node_modules` (rutas, permisos y
contenido), `npm pack`, instalar desde el .tgz y desde el registro, `npm diff`, las cabeceras de `node-gyp` y Trivy.
