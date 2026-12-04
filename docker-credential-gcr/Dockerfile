FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v2.2.3

WORKDIR /build
RUN set -eu; \
    archive="docker-credential-gcr_linux_${TARGETARCH}-${VERSION#v}.tar.gz"; \
    release="https://github.com/GoogleCloudPlatform/docker-credential-gcr/releases/download/${VERSION}"; \
    curl -fsSLO "$release/$archive"; \
    curl -fsSLO "$release/checksums.txt"; \
    awk -v archive="$archive" '$2 == archive { print }' checksums.txt | sha256sum --check --strict; \
    tar -xzf "$archive" docker-credential-gcr; \
    readelf -d docker-credential-gcr

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/docker-credential-gcr /docker-credential-gcr
