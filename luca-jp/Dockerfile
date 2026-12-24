FROM mirror.gcr.io/library/ruby:4.0-trixie AS builder

ARG VERSION=v0.22.2

WORKDIR /out
RUN set -eu; \
    printf '%s\n' \
      "source 'https://rubygems.org'" \
      "gem 'luca-jp', '= ${VERSION#v}'" \
      "gem 'mail'" \
      > Gemfile; \
    bundle config set --local path '.gems'; \
    bundle config set --local bin '.'; \
    bundle install --standalone; \
    bundle binstubs luca-jp lucasalary lucabook lucadeal --standalone --shebang=ruby; \
    rm -rf .gems/ruby/*/cache .gems/ruby/*/doc; \
    chmod 0555 /out/luca-jp /out/luca-salary /out/luca-book /out/luca-deal; \
    mkdir -p /verify; \
    cp -a /out/luca-jp /out/luca-salary /out/luca-book /out/luca-deal /out/.gems /verify/; \
    /verify/luca-jp version; \
    /verify/luca-salary version; \
    /verify/luca-book version; \
    /verify/luca-deal version; \
    ruby -I/verify/.gems -rbundler/setup -rmail -rluca_salary -rluca_salary/jp -e 'puts "mail=#{Mail::VERSION::STRING} driver=#{LucaSalary::Jp} (#{LucaSalaryJp::VERSION})"'; \
    rm -rf /verify

FROM scratch
LABEL maintainer="Unicorn Research Ltd."
COPY --from=builder /out/luca-jp /out/luca-salary /out/luca-book /out/luca-deal /
COPY --from=builder /out/.gems /.gems
