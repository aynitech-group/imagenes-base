# =============================================================================
#  Base dorada: postgres 19 (Alpine 3.25) — ghcr.io/aynitech-group/dorada:postgres-19
# =============================================================================
#  La imagen oficial, con tres correcciones aplicadas DE FABRICA (los escaneres
#  analizan la imagen base tal cual se publica, no las ordenes de quien la usa):
#    1. `apk upgrade`: instala los parches de Alpine publicados tras el digest.
#    2. Se elimina gosu y su enlace su-exec: solo sirven para bajar de root al
#       arrancar, y los contenedores que parten de esta base ya arrancan como
#       postgres. Ese binario (Go stdlib congelada) concentraba ~60 CVE.
#    3. Asercion: la construccion FALLA si quedara algun binario compilado con
#       Go en los directorios de ejecutables. La limpieza queda demostrada en
#       el propio build, no prometida en un comentario.
#  La variante con gosu (`dorada:postgres-16-con-gosu`) se retiro el 21-nov-2026:
#  ningun proyecto la usaba (ver «Bases retiradas» en el README).
#  Desde PostgreSQL 18 la imagen oficial guarda los datos en
#  /var/lib/postgresql/<version>/docker (PGDATA) y declara el volumen en
#  /var/lib/postgresql. Al pasar de 16 a 19: volumen NUEVO y los datos con
#  pg_dumpall/psql (o pg_upgrade); los archivos de la 16 no los lee la 19.
FROM postgres:19.0-alpine3.25@sha256:5ff02674c0b20dbb699e58729e56619dec69c9f3f691f303b629c0326f552c89

LABEL org.opencontainers.image.source="https://github.com/aynitech-group/imagenes-base" \
      org.opencontainers.image.description="PostgreSQL 19 Alpine oficial + parches apk, sin gosu/su-exec (0 binarios Go). Base corporativa Aynitech." \
      org.opencontainers.image.licenses="PostgreSQL"

RUN apk upgrade --no-cache \
    && rm -f /usr/local/bin/gosu /usr/local/bin/su-exec \
    && ! grep -rqs "go1\." /usr/local/bin /usr/bin /bin /sbin

USER postgres
