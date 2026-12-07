FROM debian:trixie-slim

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends ca-certificates curl; \
    curl -fsSLo /usr/share/keyrings/isc-stork.asc https://dl.cloudsmith.io/public/isc/stork/gpg.77F64EC28053D1FB.key; \
    printf '%s\n' 'deb [signed-by=/usr/share/keyrings/isc-stork.asc] https://dl.cloudsmith.io/public/isc/stork/deb/debian trixie main' \
        > /etc/apt/sources.list.d/isc-stork.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends 'isc-stork-server=2.6.0.*'; \
    apt-get purge -y --auto-remove curl; \
    rm -rf /var/lib/apt/lists/*

USER stork-server
CMD ["stork-server"]
