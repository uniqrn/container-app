FROM gcr.io/distroless/cc-debian13:nonroot@sha256:147226966a55b5d45e282d5c504872f2b0abcc2ef2a3a7eba44f8e175f872bdd AS cc

FROM mirror.gcr.io/library/rust:trixie@sha256:d8efef4176c256ac3b3a94cb964ce570e37906df5a818b4e8a0993a886b5932f AS builder

ARG TARGETARCH
ARG VERSION=v0.3.0

RUN apt-get update \
    && apt-get install -y --no-install-recommends cmake \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build
RUN git clone --depth 1 \
    --branch "limon/${VERSION}" \
    https://github.com/uniqrn/citrus.git \
    .

RUN cargo build --release --locked --package citrus-limon

COPY --from=cc /usr/lib/ /tmp/cc-usr-lib/
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64) gnu_arch=x86_64-linux-gnu ;; \
        arm64) gnu_arch=aarch64-linux-gnu ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    mkdir -p /built/bin /built/lib; \
    cp /build/target/release/citrus-limon /built/citrus-limon; \
    chmod 0555 /built/citrus-limon; \
    ln -s ../citrus-limon /built/bin/citrus-limon; \
    cp "/tmp/cc-usr-lib/${gnu_arch}/libgcc_s.so.1" /built/lib/libgcc_s.so.1; \
    chmod 0444 /built/lib/libgcc_s.so.1; \
    ldd /built/citrus-limon; \
    readelf -d /built/citrus-limon

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder /built/ /
