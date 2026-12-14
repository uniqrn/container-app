FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v2.2.3

WORKDIR /build
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    archive="binaries-manifest-tool-${VERSION#v}.tar.gz"; \
    binary="manifest-tool-linux-${TARGETARCH}"; \
    release="https://github.com/estesp/manifest-tool/releases/download/${VERSION}"; \
    curl -fsSLO "$release/$archive"; \
    curl -fsSLO "$release/$archive.sha256sum"; \
    awk -v archive="$archive" '$2 == archive || $2 == "*" archive { print }' "$archive.sha256sum" | sha256sum --check --strict; \
    tar -xzf "$archive" "$binary"; \
    mv "$binary" manifest-tool; \
    readelf -d manifest-tool; \
    ! readelf -d manifest-tool | grep -q '(NEEDED)'

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/manifest-tool /manifest-tool
