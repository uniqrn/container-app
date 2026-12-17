FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v3.12.1

WORKDIR /build
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    archive="dasel_linux_${TARGETARCH}.gz"; \
    release="https://github.com/TomWright/dasel/releases/download/${VERSION}"; \
    curl -fsSLO "$release/$archive"; \
    gzip -d -c "$archive" > dasel; \
    readelf -d dasel; \
    ! readelf -d dasel | grep -q '(NEEDED)'

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/dasel /dasel
