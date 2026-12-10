FROM buildpack-deps:trixie AS builder

ARG VERSION=2026.94

WORKDIR /build
RUN git clone --depth 1 -b "DROPBEAR_${VERSION}" https://github.com/mkj/dropbear.git .
COPY localoptions.h /build/
RUN ./configure --enable-bundled-libtom
RUN sed -i 's/-lz\b/-l:libz.a/g' Makefile
RUN make PROGRAMS=dropbear \
    && strip dropbear
RUN ldd dropbear


FROM scratch
LABEL maintainer "Unicorn Research Ltd."
COPY --from=builder --chmod=0555 /build/dropbear /dropbear
