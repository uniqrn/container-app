FROM mirror.gcr.io/library/rust:trixie@sha256:d8efef4176c256ac3b3a94cb964ce570e37906df5a818b4e8a0993a886b5932f AS builder

ARG VERSION=v0.3.0

RUN apt-get update \
    && apt-get install -y --no-install-recommends cmake \
    && rm -rf /var/lib/apt/lists/*

# rustc explicitly passes -nodefaultlibs -lgcc_s on glibc targets, so
# -C link-arg=-static-libgcc is ignored. Wrap cc to link libgcc_eh/libgcc
# statically so citrus-limon runs on distroless/base without shipping
# libgcc_s.so.1.
RUN printf '%s\n' \
      '#!/bin/sh' \
      'set -eu' \
      'i=0' \
      'count=$#' \
      'while [ "$i" -lt "$count" ]; do' \
      '  arg="$1"' \
      '  shift' \
      '  if [ "$arg" = "-lgcc_s" ]; then' \
      '    set -- "$@" "-Wl,-Bstatic" "-Wl,--start-group" "-lgcc_eh" "-lgcc" "-Wl,--end-group" "-Wl,-Bdynamic"' \
      '  else' \
      '    set -- "$@" "$arg"' \
      '  fi' \
      '  i=$((i + 1))' \
      'done' \
      'exec cc "$@"' \
      > /usr/local/bin/cc-static-libgcc \
    && chmod 0755 /usr/local/bin/cc-static-libgcc

WORKDIR /build
RUN git clone --depth 1 \
    --branch "limon/${VERSION}" \
    https://github.com/uniqrn/citrus.git \
    .

RUN RUSTFLAGS="-C linker=/usr/local/bin/cc-static-libgcc" \
    cargo build --release --locked --package citrus-limon

RUN set -eu; \
    readelf -d /build/target/release/citrus-limon; \
    ! readelf -d /build/target/release/citrus-limon | grep -q 'libgcc_s'; \
    ldd /build/target/release/citrus-limon

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/target/release/citrus-limon /citrus-limon
