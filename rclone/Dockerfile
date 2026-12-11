FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v1.76.1

RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build
RUN set -eu; \
    distribution="rclone-${VERSION}-linux-${TARGETARCH}"; \
    archive="$distribution.zip"; \
    release="https://downloads.rclone.org/${VERSION}"; \
    curl -fsSLO "$release/$archive"; \
    curl -fsSLO "$release/SHA256SUMS"; \
    awk -v archive="$archive" '$2 == archive || $2 == "*" archive { print }' SHA256SUMS | sha256sum --check --strict; \
    unzip -j "$archive" "$distribution/rclone"; \
    readelf -d rclone

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/rclone /rclone
