FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v1.9.4

WORKDIR /build
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64) archive_arch=x86_64 ;; \
        arm64) archive_arch=arm64 ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    archive="grpcurl_${VERSION#v}_linux_${archive_arch}.tar.gz"; \
    checksums="grpcurl_${VERSION#v}_checksums.txt"; \
    release="https://github.com/fullstorydev/grpcurl/releases/download/${VERSION}"; \
    curl -fsSLO "$release/$archive"; \
    curl -fsSLO "$release/$checksums"; \
    awk -v archive="$archive" '$2 == archive || $2 == "*" archive { print }' "$checksums" | sha256sum --check --strict; \
    tar -xzf "$archive" grpcurl; \
    readelf -d grpcurl; \
    ! readelf -d grpcurl | grep -q '(NEEDED)'

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/grpcurl /grpcurl
