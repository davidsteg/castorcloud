# Egress proxy of a custom stack (docs/stacks.md). Built on each STACKS node
# by castord (rust/crates/castord/src/stacks/edge.rs) as castor.local/egress:2.
# A static binary on an empty image: no shell, no runtime, nothing else to use.
FROM rust:1.99-alpine@sha256:44819b27be4c97b0e4d7203bd2e02c4820f97700211b6a37fb4c246a2de59383 AS build
WORKDIR /src
COPY Cargo.toml Cargo.lock ./
COPY src src
RUN cargo build --release --locked && cp target/release/castor-egress /castor-egress

FROM scratch
COPY --from=build /castor-egress /castor-egress
USER 65534:65534
ENTRYPOINT ["/castor-egress"]
