# Base dorada corporativa de Redis 8.12 (13-dic-2026): la imagen oficial
# redis:8.12-alpine con los parches de Alpine publicados después de su digest.
# Existe porque Alpine solo empaqueta Redis 8.8 (también en 3.25) y la oficial,
# como pasó con redis:7.4-alpine, tarda en reconstruirse cuando Alpine publica
# parches (OpenSSL, zlib…). La oficial parte de Alpine 3.23 (soporte hasta
# nov-2027). No cambia el usuario (redis, uid 999 / gid 1000), la configuración
# ni el punto de entrada. Aserción: la construcción FALLA si quedara algún paquete
# por debajo del mínimo corregido o algún binario compilado con Go (como el gosu
# que retira la dorada de postgres).
# Catálogo y huellas: https://github.com/aynitech-group/imagenes-base
FROM redis:8.12.2-alpine3.23@sha256:7c001f908c1ff6b7cb87fabf75dce17abea4de0f4a4a1e26d94a43a7c2a4ddb2

LABEL org.opencontainers.image.source="https://github.com/aynitech-group/imagenes-base"

# La actualización nocturna pasa aquí una marca nueva cuando el repositorio de
# Alpine tiene parches que esta imagen aún no lleva: invalida la caché desde
# este punto y el `apk upgrade` se vuelve a ejecutar.
ARG PARCHES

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
 && ! grep -rqs "go1\." /usr/local/bin /usr/bin /bin /sbin \
 && redis-server --version \
 && echo "asercion OK: parches de Alpine aplicados, sin binarios Go"
