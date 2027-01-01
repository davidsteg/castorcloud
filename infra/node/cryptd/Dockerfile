# Short-lived helper that manages per-tenant LUKS2 volumes on a node.
# Run privileged with /srv/pc mounted rshared; keys arrive on stdin only.
FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk add --no-cache cryptsetup device-mapper e2fsprogs e2fsprogs-extra util-linux
COPY cryptd.sh /usr/local/bin/cryptd
RUN chmod +x /usr/local/bin/cryptd
ENTRYPOINT ["/usr/local/bin/cryptd"]
