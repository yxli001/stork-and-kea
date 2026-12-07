FROM debian:trixie-slim

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends ca-certificates curl; \
    curl -fsSLo /usr/share/keyrings/isc-kea.asc https://dl.cloudsmith.io/public/isc/kea-3-2/gpg.720DD962343B440F.key; \
    curl -fsSLo /usr/share/keyrings/isc-stork.asc https://dl.cloudsmith.io/public/isc/stork/gpg.77F64EC28053D1FB.key; \
    printf '%s\n' \
        'deb [signed-by=/usr/share/keyrings/isc-kea.asc] https://dl.cloudsmith.io/public/isc/kea-3-2/deb/debian trixie main' \
        'deb [signed-by=/usr/share/keyrings/isc-stork.asc] https://dl.cloudsmith.io/public/isc/stork/deb/debian trixie main' \
        > /etc/apt/sources.list.d/isc.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        'isc-kea-dhcp4=3.2.1-*' 'isc-kea-pgsql=3.2.1-*' 'isc-kea-admin=3.2.1-*' \
        'isc-kea-hooks=3.2.1-*' \
        'isc-stork-agent=2.6.0.*' postgresql-client; \
    apt-get purge -y --auto-remove curl; \
    rm -rf /var/lib/apt/lists/*; \
    install -d -m 0750 /run/kea

COPY kea-dhcp4.conf /etc/kea/kea-dhcp4.conf
ENV KEA_CONTROL_SOCKET_DIR=/run/kea
CMD ["kea-dhcp4", "-c", "/etc/kea/kea-dhcp4.conf"]
