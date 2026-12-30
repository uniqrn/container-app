FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=1.101.0

WORKDIR /work
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64) host_triple=x86_64-unknown-linux-gnu ;; \
        arm64) host_triple=aarch64-unknown-linux-gnu ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    dist="https://static.rust-lang.org/dist"; \
    install_tar() { \
        pkg="$1"; \
        archive="${pkg}.tar.xz"; \
        curl -fsSLO "${dist}/${archive}"; \
        curl -fsSLO "${dist}/${archive}.sha256"; \
        sha256sum --check --strict "${archive}.sha256"; \
        tar -xJf "$archive"; \
        if [ "${2:-}" != "" ]; then \
            "${pkg}/install.sh" --prefix=/built --disable-ldconfig --components="$2"; \
        else \
            "${pkg}/install.sh" --prefix=/built --disable-ldconfig; \
        fi; \
        rm -rf "$pkg" "$archive" "${archive}.sha256"; \
    }; \
    components="rustc,rust-std-${host_triple},cargo,rust-analyzer-preview,rustfmt-preview,clippy-preview,llvm-tools-preview"; \
    install_tar "rust-${VERSION}-${host_triple}" "$components"; \
    for target in aarch64-unknown-linux-gnu aarch64-unknown-linux-musl; do \
        if [ "$target" != "$host_triple" ]; then \
            install_tar "rust-std-${VERSION}-${target}"; \
        fi; \
    done; \
    /built/bin/rustc --version; \
    /built/bin/cargo --version; \
    /built/bin/rustfmt --version; \
    /built/bin/cargo-clippy --version; \
    /built/bin/rust-analyzer --version; \
    test -d /built/lib/rustlib/aarch64-unknown-linux-gnu/lib; \
    test -d /built/lib/rustlib/aarch64-unknown-linux-musl/lib; \
    ldd /built/bin/rustc

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder /built/ /
