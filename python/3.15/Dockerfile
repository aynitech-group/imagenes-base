# Base dorada corporativa de Python 3.15 sobre Alpine 3.25 (13-dic-2026): la imagen
# oficial python:3.15-alpine3.25 (ya trae la 3.15.3, así que no hace falta compilar
# Python como en la receta de 3.12) con los parches del sistema publicados después
# de su digest y pip al día. La aserción final impide publicar si Python no es la
# versión esperada, si ssl/sqlite3 no cargan, si pip queda por debajo de 26.2 o si
# OpenSSL, zlib o musl de Alpine quedan por debajo del mínimo corregido.
# Nota: pip lleva dentro pkg_resources copiado de setuptools 70.3.0 y lo declara en su
# SBOM (pip/_vendor/bom.cdx.json); algunos escáneres lo cuentan como setuptools 70.3.0.
# No tiene arreglo hasta que pip actualice esa copia.
# Catálogo y huellas: https://github.com/aynitech-group/imagenes-base
FROM python:3.15.3-alpine3.25@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b

LABEL org.opencontainers.image.source="https://github.com/aynitech-group/imagenes-base"

# La actualización nocturna pasa aquí una marca nueva cuando el repositorio de Alpine
# o pip tienen parches que esta imagen aún no lleva: invalida la caché desde este punto.
ARG PARCHES

RUN set -eu \
 && apk upgrade --no-cache \
 && rm -rf /var/cache/apk/* \
 && for req in libssl3=3.5.10-r0 libcrypto3=3.5.10-r0 zlib=1.4-r0 musl=1.2.6-r7; do \
      pkg=${req%%=*}; min=${req#*=}; \
      v=$(apk list -I "$pkg" 2>/dev/null | sed -n "s/^$pkg-\([0-9][^ ]*\) .*/\1/p" | head -n 1); \
      [ -n "$v" ] || { echo "falta $pkg"; exit 1; }; \
      [ "$(apk version -t "$v" "$min")" != "<" ] || { echo "VULNERABLE: $pkg $v (mínimo $min)"; exit 1; }; \
      echo "$pkg $v (mínimo $min)"; \
    done \
 && PIP_ROOT_USER_ACTION=ignore python3 -m pip install --no-cache-dir --upgrade 'pip>=26.2' \
 && test "$(python3 -c 'import platform;print(platform.python_version())')" = "$PYTHON_VERSION" \
 && python3 -c 'import ssl, sqlite3, hashlib, zlib, ctypes; print("asercion OK: Python", __import__("sys").version.split()[0], "|", ssl.OPENSSL_VERSION)' \
 && python3 -c 'import pip, sys; v = tuple(int(x) for x in pip.__version__.split(".")[:2]); print("asercion OK: pip", pip.__version__); sys.exit(0 if v >= (26, 2) else 1)'

CMD ["python3"]
