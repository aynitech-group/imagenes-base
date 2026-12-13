# Base dorada corporativa de ClickHouse 26.3 LTS (Alpine; soporte hasta el 26-mar-2027): la imagen oficial con
# los parches de Alpine publicados después de su digest (OpenSSL libssl3 y
# libcrypto3 3.5.10-r0, zlib 1.4-r0 y musl 1.2.6-r3; la oficial 26.3 parte de Alpine 3.24). Los escáneres analizan la base que declara el FROM
# tal cual se publica, así que el `apk upgrade` tiene que venir de fábrica y no
# en el Dockerfile de cada proyecto. No cambia nada más de la imagen oficial: ni
# el usuario, ni la configuración, ni el punto de entrada. La aserción final
# impide publicarla con algún paquete por debajo del mínimo corregido.
# Catálogo y huellas: https://github.com/aynitech-group/imagenes-base
FROM clickhouse/clickhouse-server:26.3.77.6-alpine@sha256:b2bb44184efbe5ccdbbf829df6d10d0a1c2a82b437da1ead8d54a94faa751c06

# La actualización nocturna pasa aquí una marca nueva cuando el repositorio de
# Alpine tiene parches que esta imagen aún no lleva: invalida la caché desde
# este punto y el `apk upgrade` se vuelve a ejecutar.
ARG PARCHES

RUN set -eu \
 && apk upgrade --no-cache \
 && rm -rf /var/cache/apk/* \
 && for req in libssl3=3.5.10-r0 libcrypto3=3.5.10-r0 zlib=1.4-r0 musl=1.2.6-r3 musl-utils=1.2.6-r3; do \
      pkg=${req%%=*}; min=${req#*=}; \
      v=$(apk list -I "$pkg" 2>/dev/null | sed -n "s/^$pkg-\([0-9][^ ]*\) .*/\1/p" | head -n 1); \
      [ -n "$v" ] || { echo "falta $pkg"; exit 1; }; \
      [ "$(apk version -t "$v" "$min")" != "<" ] || { echo "VULNERABLE: $pkg $v (mínimo $min)"; exit 1; }; \
      echo "$pkg $v (mínimo $min)"; \
    done \
 && clickhouse-server --version \
 && echo "asercion OK: parches de Alpine aplicados"
