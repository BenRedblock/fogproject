FROM php:8.2-apache-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libcurl4-openssl-dev \
        libfreetype6-dev \
        libicu-dev \
        libjpeg62-turbo-dev \
        libldap2-dev \
        libonig-dev \
        libpng-dev \
        libxml2-dev \
        libzip-dev \
        unzip \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-configure ldap \
    && docker-php-ext-install -j"$(nproc)" \
        curl \
        gettext \
        gd \
        intl \
        ldap \
        mbstring \
        mysqli \
        pdo_mysql \
        soap \
        sockets \
        zip \
    && a2enmod headers rewrite \
    && mkdir -p /opt/fog/cache /opt/fog/log /opt/fog/pki /opt/fog/plugins \
    && chown -R www-data:www-data /opt/fog \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer
COPY .devcontainer/apache-vhost.conf /etc/apache2/sites-available/000-default.conf
COPY .devcontainer/entrypoint.sh /usr/local/bin/fog-dev-entrypoint

RUN groupadd --gid 1000 vscode \
    && useradd --uid 1000 --gid vscode --create-home --shell /bin/bash vscode \
    && chmod 0755 /usr/local/bin/fog-dev-entrypoint

ENTRYPOINT ["/usr/local/bin/fog-dev-entrypoint"]
CMD ["apache2-foreground"]
