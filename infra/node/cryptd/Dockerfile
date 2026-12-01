# Short-lived helper that manages per-tenant LUKS2 volumes on a node.
# Run privileged with /srv/pc mounted rshared; keys arrive on stdin only.
FROM alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf
RUN apk add --no-cache cryptsetup device-mapper e2fsprogs e2fsprogs-extra util-linux
COPY cryptd.sh /usr/local/bin/cryptd
RUN chmod +x /usr/local/bin/cryptd
ENTRYPOINT ["/usr/local/bin/cryptd"]
