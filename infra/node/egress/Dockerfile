# Egress proxy of a custom stack (docs/stacks.md). Built on each STACKS node
# by castord (rust/crates/castord/src/stacks/edge.rs) as castor.local/egress:2.
# A static binary on an empty image: no shell, no runtime, nothing else to use.
FROM rust:1.101-alpine@sha256:8d4d01b8a90fa378730b35ca7a07c6dae02c95a3b4ca5e4905807206f26ae997 AS build
WORKDIR /src
COPY Cargo.toml Cargo.lock ./
COPY src src
RUN cargo build --release --locked && cp target/release/castor-egress /castor-egress

FROM scratch
COPY --from=build /castor-egress /castor-egress
USER 65534:65534
ENTRYPOINT ["/castor-egress"]
