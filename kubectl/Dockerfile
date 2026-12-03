FROM mirror.gcr.io/buildpack-deps:trixie@sha256:e7fa9e45c297f7b752fb6337df32cd744f354b3d7494195e151ece03fdb7e3e8 AS builder

ARG TARGETARCH
ENV VERSION=v1.36.7

WORKDIR /build
RUN curl -fsSLO "https://dl.k8s.io/release/${VERSION}/bin/linux/${TARGETARCH}/kubectl"
RUN curl -fsSLO "https://dl.k8s.io/release/${VERSION}/bin/linux/${TARGETARCH}/kubectl.sha256"
RUN echo "$(cat kubectl.sha256) kubectl" | sha256sum --check
RUN readelf -d kubectl


FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/kubectl /kubectl
