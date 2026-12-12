FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ARG VERSION=v0.172.2

WORKDIR /build
RUN curl -fsSLO "https://github.com/gohugoio/hugo/releases/download/${VERSION}/hugo_${VERSION#v}_linux-${TARGETARCH}.tar.gz"
RUN curl -fsSLO "https://github.com/gohugoio/hugo/releases/download/${VERSION}/hugo_${VERSION#v}_checksums.txt"
RUN sha256sum --check --ignore-missing "hugo_${VERSION#v}_checksums.txt"
RUN tar -xzf "hugo_${VERSION#v}_linux-${TARGETARCH}.tar.gz" hugo
RUN readelf -d hugo

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/hugo /hugo
