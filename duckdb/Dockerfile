FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v2.0.1

WORKDIR /build
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    archive="duckdb-cli-linux-${TARGETARCH}.tar.gz"; \
    release="https://github.com/duckdb/duckdb/releases/download/${VERSION}"; \
    curl -fsSLO "$release/$archive"; \
    tar -xzf "$archive" duckdb; \
    ldd duckdb; \
    readelf -d duckdb

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/duckdb /duckdb
