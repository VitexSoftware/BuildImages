# Ubuntu Resolute Raccoon (26.04) with VitexSoftware APT repo configured
FROM ubuntu:resolute

ARG REPO_URL=https://repo.vitexsoftware.com
ARG KEY_URL=https://repo.vitexsoftware.com/KEY.gpg

ENV DEBIAN_FRONTEND=noninteractive

COPY scripts/add-vitexsoftware-apt.sh /usr/local/bin/add-vitexsoftware-apt.sh
COPY ubuntu/resolute/locale.alias /usr/share/locale/locale.alias
RUN chmod +x /usr/local/bin/add-vitexsoftware-apt.sh \
    && echo 'Acquire::Check-Valid-Until "false";' >> /etc/apt/apt.conf.d/10no-check-valid-until \
    && echo 'Acquire::AllowInsecureRepositories "true";' >> /etc/apt/apt.conf.d/99allow-insecure \
    && echo 'APT::Get::AllowUnauthenticated "true";' >> /etc/apt/apt.conf.d/99allow-unauth \
    && apt-get update \
    && apt-get install -y --allow-unauthenticated --no-install-recommends ca-certificates curl gnupg debconf-utils software-properties-common \
    && add-apt-repository -y universe \
    && echo 'pbuilder pbuilder/mirrorsite string http://deb.debian.org/debian' | debconf-set-selections \
    && add-vitexsoftware-apt.sh resolute "$REPO_URL" "$KEY_URL" \
    && apt-get update \
&& apt-get install -y --no-install-recommends \
       build-essential devscripts pbuilder sudo aptitude fakeroot git \
       php php-intl php-xml php-mbstring phpunit composer \
       gettext locales locales-all \
       exim4 mailutils unzip lsb-release procps \
    && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen \
    && echo "cs_CZ.UTF-8 UTF-8" >> /etc/locale.gen \
    && locale-gen en_US.UTF-8 cs_CZ.UTF-8 \
    && localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8 \
    && update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 LANGUAGE=en_US:en \
    && sed -i -e '/sendmail_path/c\sendmail_path="cat - >> /tmp/mailfile"' /etc/php/*/*/php.ini \
    && for d in /etc/php/*/cli/conf.d; do printf 'session.upload_progress.enabled=0\nfatal_error_backtraces=0\n' > "$d/99-php2shell.ini"; done \
    && php -v | head -1 \
    && touch /tmp/mailfile \
    && chmod uog+rw /tmp/mailfile \
    && (getent group 222 >/dev/null || groupadd -g 222 jenkins) \
    && (id -u 222 >/dev/null 2>/dev/null || useradd -m -u 222 -g 222 -s /bin/bash -G sudo jenkins) \
    && echo 'jenkins ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/jenkins \
    && chmod 0440 /etc/sudoers.d/jenkins \
    && rm -rf /var/lib/apt/lists*

# PHP 8.6 from deb.sury.org for forward-compatibility tests. The distro PHP
# stays the default (update-alternatives is reset below) so that package
# builds keep resolving dependencies against the distribution's PHP.
RUN DISTRO_PHP="$(readlink -f "$(command -v php)")" \
    && curl -fsSL https://packages.sury.org/php/apt.gpg | gpg --dearmor -o /etc/apt/keyrings/sury-php.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/sury-php.gpg] https://packages.sury.org/php/ resolute main" > /etc/apt/sources.list.d/sury-php.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends php8.6-cli php8.6-intl php8.6-xml php8.6-mbstring \
    && update-alternatives --set php "$DISTRO_PHP" \
    && php -v | head -1 \
    && php8.6 -v | head -1 \
    && rm -rf /var/lib/apt/lists*

CMD ["bash"]
