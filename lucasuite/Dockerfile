FROM mirror.gcr.io/library/ruby:4.0-trixie AS builder

ARG VERSION=v0.6.0

WORKDIR /out
RUN set -eu; \
    printf '%s\n' \
      "source 'https://rubygems.org'" \
      "gem 'lucasuite', '= ${VERSION#v}'" \
      "gem 'mail'" \
      "gem 'sghtmltopdf'" \
      > Gemfile; \
    bundle config set --local path '.gems'; \
    bundle config set --local bin '.'; \
    bundle install --standalone; \
    bundle binstubs lucabook lucadeal lucasalary --standalone --shebang=ruby; \
    rm -rf .gems/ruby/*/cache .gems/ruby/*/doc; \
    chmod 0555 /out/luca-book /out/luca-deal /out/luca-salary; \
    mkdir -p /verify; \
    cp -a /out/luca-book /out/luca-deal /out/luca-salary /out/.gems /verify/; \
    /verify/luca-book version; \
    /verify/luca-deal version; \
    /verify/luca-salary version; \
    ruby -I/verify/.gems -rbundler/setup -rmail -rsghtmltopdf -e 'puts "mail=#{Mail::VERSION::STRING} sghtmltopdf=ok"'; \
    rm -rf /verify

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder /out/luca-book /out/luca-deal /out/luca-salary /
COPY --from=builder /out/.gems /.gems
