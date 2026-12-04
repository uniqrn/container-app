FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v0.22.1

WORKDIR /build
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64) archive_arch=x86_64 ;; \
        arm64) archive_arch=arm64 ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    archive="go-containerregistry_Linux_${archive_arch}.tar.gz"; \
    release="https://github.com/google/go-containerregistry/releases/download/${VERSION}"; \
    curl -fsSLO "$release/$archive"; \
    curl -fsSLO "$release/checksums.txt"; \
    awk -v archive="$archive" '$2 == archive || $2 == "*" archive { print }' checksums.txt | sha256sum --check --strict; \
    tar -xzf "$archive" gcrane; \
    readelf -d gcrane

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/gcrane /gcrane
