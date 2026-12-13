# Base dorada corporativa de Node 26 LTS (13-dic-2026): node:26-alpine3.25 con las correcciones
# publicadas aplicadas. El npm que trae la base arrastra copias propias de
# paquetes con CVE ya corregidos en el registro (brace-expansion, ip-address,
# pacote, sigstore, picomatch, http-cache-semantics, postcss-selector-parser,
# undici, glob, minimatch); aquí se sube npm a la última versión y se sustituye
# CADA copia restante por su versión corregida. glob y minimatch solo tienen la
# corrección en su versión mayor nueva (14.0.2 y 11.0.1), que pide paquetes que
# el npm de la base no trae: cada versión nueva se copia con sus dependencias en
# su propio node_modules, y la prueba de abajo comprueba que npm sigue
# funcionando con ellas. corepack y yarn se retiran:
# ningún proyecto corporativo los usa y son superficie de ataque. La aserción
# final impide publicar una base con alguna copia por debajo del mínimo corregido,
# y la del principio, con OpenSSL o zlib de Alpine por debajo del mínimo.
# tar (7-dic-2026): la corrección de sus CVE está solo en tar 8, que es una API
# nueva, y ningún npm publicado la usa todavía. Se aplican al npm los cambios de
# código de la migración a tar 8 preparada para npm, pacote, node-gyp y
# libnpmdiff (parches revisados en tar8/, ver tar8/LEEME.md) y se pone tar 8.
# Cambiar solo el paquete dejaría npm roto con el escáner en 0; la prueba del
# final instala, empaqueta y compara de verdad.
# Catálogo y huellas: https://github.com/aynitech-group/imagenes-base
FROM node:26.15.0-alpine3.25@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e

# La actualización nocturna pasa aquí una marca nueva cuando el repositorio de
# Alpine o npm tienen parches que esta imagen aún no lleva: invalida la caché
# desde este punto y todo lo de abajo se vuelve a ejecutar.
ARG PARCHES

# Los parches de tar8/ (unos KB) se copian aquí y se borran en el mismo paso.
# COPY y no RUN --mount: también construye con el constructor clásico (sin buildx).
COPY tar8/ /tmp/tar8/

# La imagen oficial deja un índice de apk viejo en /var/cache/apk: se borra.
RUN set -eu \
 && apk upgrade --no-cache \
 && rm -rf /var/cache/apk/* \
 && for req in libssl3=3.5.10-r0 libcrypto3=3.5.10-r0 zlib=1.4-r0; do \
      pkg=${req%%=*}; min=${req#*=}; \
      v=$(apk list -I "$pkg" 2>/dev/null | sed -n "s/^$pkg-\([0-9][^ ]*\) .*/\1/p" | head -n 1); \
      [ -n "$v" ] || { echo "falta $pkg"; exit 1; }; \
      [ "$(apk version -t "$v" "$min")" != "<" ] || { echo "VULNERABLE: $pkg $v (mínimo $min)"; exit 1; }; \
      echo "$pkg $v (mínimo $min)"; \
    done \
 && npm install -g npm@latest --no-fund --no-audit \
 && cd /tmp \
 && for spec in brace-expansion@latest ip-address@latest http-cache-semantics@latest \
                postcss-selector-parser@latest undici@6 glob@latest minimatch@latest; do \
      pkg=${spec%@*}; \
      rm -rf /tmp/pkg && mkdir -p /tmp/pkg; \
      ( cd /tmp/pkg && npm install --no-save --no-package-lock --ignore-scripts --no-audit --no-fund "$spec" >/dev/null ); \
      rm -f /tmp/pkg/node_modules/.package-lock.json; \
      for d in $(find /usr/local/lib/node_modules -type d -name "$pkg"); do \
        { [ -f "$d/package.json" ] && grep -q "\"name\": \"$pkg\"" "$d/package.json"; } || continue; \
        rm -rf "$d" && cp -a "/tmp/pkg/node_modules/$pkg" "$d"; \
        mkdir -p "$d/node_modules" && cp -a /tmp/pkg/node_modules/. "$d/node_modules/"; \
        rm -rf "$d/node_modules/$pkg"; \
        rmdir "$d/node_modules" 2>/dev/null || true; \
      done; \
    done \
 && rm -rf /tmp/pkg \
 && for d in $(find /usr/local/lib/node_modules -type d \( -name glob -o -name minimatch \)); do \
      [ -f "$d/package.json" ] || continue; \
      node -e 'require(process.argv[1])' "$d" || { echo "no carga con require: $d"; exit 1; }; \
    done \
 && N=/usr/local/lib/node_modules/npm \
 && if [ "$(node -p 'require(process.argv[1]).version.split(".")[0]' "$N/node_modules/tar/package.json")" -ge 8 ]; then \
      echo "AVISO: npm $(npm --version) ya trae tar 8: los parches de tar8/ sobran, quitarlos de la receta"; \
    else \
      rm -rf /tmp/t8 && mkdir -p /tmp/t8 \
      && ( cd /tmp/t8 && npm install --no-save --no-package-lock --ignore-scripts --no-audit --no-fund 'tar@^8.1.1' >/dev/null ) \
      && { [ "$(ls /tmp/t8/node_modules | grep -v '^\.' | tr '\n' ' ')" = "tar " ] || { echo "tar 8 trae dependencias que esta receta no copia"; exit 1; }; } \
      && apk add --no-cache --virtual .parche-tar8 patch >/dev/null \
      && for par in pacote:node_modules/pacote node-gyp:node_modules/node-gyp npm:. libnpmdiff:node_modules/libnpmdiff; do \
           n=${par%%:*}; d=$N/${par#*:}; \
           ( cd "$d" && patch -p1 -F0 -s --dry-run < "/tmp/tar8/$n.patch" ) \
             || { echo "tar8/$n.patch no aplica exacto sobre npm $(npm --version): revisar tar8/LEEME.md"; exit 1; }; \
         done \
      && for par in pacote:node_modules/pacote node-gyp:node_modules/node-gyp npm:. libnpmdiff:node_modules/libnpmdiff; do \
           n=${par%%:*}; d=$N/${par#*:}; \
           ( cd "$d" && patch -p1 -F0 -s --no-backup-if-mismatch < "/tmp/tar8/$n.patch" ) || exit 1; \
           echo "parche de tar 8 aplicado: $n"; \
         done \
      && apk del --no-cache .parche-tar8 >/dev/null \
      && for d in $(find /usr/local/lib/node_modules -type d -name tar); do \
           { [ -f "$d/package.json" ] && grep -q '"name": "tar"' "$d/package.json"; } || continue; \
           { rm -rf "$d" && cp -a /tmp/t8/node_modules/tar "$d"; } || exit 1; \
           echo "tar $(node -p 'require(process.argv[1]).version' "$d/package.json") en ${d#/usr/local/lib/node_modules/}"; \
         done \
      && rm -rf /tmp/t8 \
      && node -e ' \
         const fs=require("fs"),N=process.argv[1]; \
         for(const [p,r] of [[".","^8.1.1"],["node_modules/pacote","^8.1.1"],["node_modules/libnpmdiff","^8.1.1"],["node_modules/node-gyp","^8.0.2"]]){ \
           const f=N+"/"+p+"/package.json",j=JSON.parse(fs.readFileSync(f,"utf8")); \
           if(!j.dependencies||!j.dependencies.tar)throw new Error("sin tar en "+f); \
           j.dependencies.tar=r;fs.writeFileSync(f,JSON.stringify(j,null,2)+"\n")}' "$N"; \
    fi \
 && rm -rf /tmp/tar8 \
 && rm -rf /usr/local/lib/node_modules/corepack /usr/local/bin/corepack \
           /usr/local/bin/yarn /usr/local/bin/yarnpkg /opt/yarn* \
 && npm cache clean --force \
 && node -e ' \
    const fs=require("fs"),path=require("path"); \
    const MIN={"brace-expansion":"5.0.12","ip-address":"10.7.1","http-cache-semantics":"4.3.0", \
               "postcss-selector-parser":"7.1.6","picomatch":"4.0.4","pacote":"21.5.1", \
               "sigstore":"4.1.1","@sigstore/core":"3.2.1","undici":"6.29.1", \
               "glob":"14.0.2","minimatch":"11.0.1","tar":"8.1.1"}; \
    const cmp=(a,b)=>{const x=String(a).split(".").map(n=>parseInt(n)||0),y=String(b).split(".").map(n=>parseInt(n)||0); \
      for(let i=0;i<3;i++){if(x[i]!==y[i])return x[i]-y[i]}return 0}; \
    let bad=[]; \
    (function walk(d){for(const e of fs.readdirSync(d,{withFileTypes:true})){const p=path.join(d,e.name); \
      if(e.isDirectory())walk(p); \
      else if(e.name==="package.json"){try{const j=JSON.parse(fs.readFileSync(p)); \
        if(MIN[j.name]&&j.version&&cmp(j.version,MIN[j.name])<0)bad.push(j.name+"@"+j.version+" en "+p)}catch(_){}}}})("/usr/local/lib/node_modules"); \
    if(bad.length){console.error("VULNERABLES:\n"+bad.join("\n"));process.exit(1)} \
    if(fs.existsSync("/usr/local/bin/yarn")||fs.existsSync("/usr/local/lib/node_modules/corepack")){console.error("corepack/yarn siguen presentes");process.exit(1)} \
    console.log("asercion OK: npm "+require("child_process").execSync("npm --version").toString().trim()+", sin copias vulnerables, sin corepack/yarn")' \
 && mkdir -p /tmp/prueba-npm && cd /tmp/prueba-npm \
 && printf '{"name":"prueba","version":"1.0.0","bin":{"prueba":"index.js"},"files":["index.js"]}' > package.json \
 && printf '#!/usr/bin/env node\nmodule.exports = 1\n' > index.js \
 && npm pack >/dev/null \
 && { tar -tvzf prueba-1.0.0.tgz | grep -q '^-rwxr-xr-x .* package/index.js$' || { echo "npm pack: falta package/index.js ejecutable"; exit 1; }; } \
 && mkdir -p /tmp/prueba-uso && cd /tmp/prueba-uso \
 && printf '{"name":"uso","version":"1.0.0"}' > package.json \
 && npm install --no-fund --no-audit /tmp/prueba-npm/prueba-1.0.0.tgz semver@7.6.3 >/dev/null \
 && { [ "$(node -p 'require("prueba")')" = 1 ] && [ -x node_modules/.bin/prueba ] || { echo "npm install: el paquete del .tgz no quedó bien"; exit 1; }; } \
 && { [ "$(node -p 'require("semver").valid("1.2.3")')" = 1.2.3 ] || { echo "npm install: semver del registro no quedó bien"; exit 1; }; } \
 && rm -rf node_modules && npm ci --no-fund --no-audit >/dev/null \
 && { [ "$(node -p 'require("semver/package.json").version')" = 7.6.3 ] || { echo "npm ci: no reinstaló lo del lockfile"; exit 1; }; } \
 && { npm diff --diff=semver@7.6.2 --diff=semver@7.6.3 --diff-name-only | grep -qx package.json || { echo "npm diff no funciona"; exit 1; }; } \
 && cd / && rm -rf /tmp/prueba-npm /tmp/prueba-uso \
 && npm cache clean --force \
 && echo "prueba OK: npm $(npm --version) con tar $(node -p 'require("/usr/local/lib/node_modules/npm/node_modules/tar/package.json").version') empaqueta, instala (.tgz y registro), hace ci y diff"
