FROM php:8.2-fpm-alpine
RUN apk add --no-cache \
    bash \
    curl \
    tar \
    gzip \
    libpng libpng-dev \
    libjpeg-turbo libjpeg-turbo-dev \
    freetype freetype-dev \
    libzip-dev \
    libxml2-dev \
    icu-dev \
    oniguruma-dev \
    git \
    vim \
    mariadb-connector-c-dev \
    hiredis-dev

RUN apk add --no-cache --virtual .build-deps \
    $PHPIZE_DEPS \
    autoconf \
    gcc \
    g++ \
    make

RUN docker-php-ext-configure gd --with-freetype --with-jpeg
RUN docker-php-ext-install -j"$(nproc)" \
      gd \
      mysqli \
      pdo \
      pdo_mysql \
      zip \
      intl \
      mbstring \
      xml \
      opcache
RUN pecl install redis
RUN docker-php-ext-enable redis
RUN apk del .build-deps

RUN apk del freetype-dev libpng-dev libjpeg-turbo-dev libzip-dev libxml2-dev icu-dev oniguruma-dev mariadb-connector-c-dev hiredis-dev

WORKDIR /var/www/html

RUN curl -o latest.tar.gz https://wordpress.org/latest.tar.gz
RUN tar -xzf latest.tar.gz --strip-components=1
RUN rm latest.tar.gz

COPY php.ini /usr/local/etc/php/conf.d/custom.ini

RUN chown -R www-data:www-data /var/www/html

USER www-data

EXPOSE 9000

CMD ["php-fpm"]
