# syntax=docker/dockerfile:1.7

# Shared PHP runtime foundation. Pin the PHP minor/patch image in production
# after validating it against your composer.lock and deployment environment.
FROM php:8.3-fpm-bookworm AS php-base

WORKDIR /var/www/html

RUN apt-get update && apt-get install -y --no-install-recommends \
    git curl unzip zip libpq-dev libicu-dev libzip-dev libonig-dev \
    libxml2-dev libcurl4-openssl-dev libpng-dev libjpeg62-turbo-dev libfreetype6-dev \
    libpq5 libicu72 libzip4 libonig5 libxml2 libcurl4 libpng16-16 libjpeg62-turbo libfreetype6 \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j"$(nproc)" \
       pdo_pgsql intl zip bcmath pcntl sockets gd opcache mbstring curl exif xml \
    && pecl install redis \
    && docker-php-ext-enable redis \
    && rm -rf /var/lib/apt/lists/* /tmp/pear

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
COPY docker/php/php.ini /usr/local/etc/php/conf.d/zz-app.ini

# Development target: source and dependencies are mounted by Compose.
FROM php-base AS development
RUN mkdir -p storage/framework/cache/data storage/framework/sessions \
    storage/framework/views storage/framework/testing storage/logs \
    storage/app/public \
    && chown -R www-data:www-data storage
COPY --from=node:24-bookworm-slim /usr/local/ /usr/local/

# Production PHP dependencies. composer.json and composer.lock must exist.
FROM php-base AS composer-build
COPY composer.json composer.lock ./
RUN composer install \
    --no-dev \
    --no-interaction \
    --prefer-dist \
    --no-progress \
    --no-scripts
COPY . .
RUN composer dump-autoload --no-dev --classmap-authoritative \
    && php artisan package:discover --ansi

# Build React, TypeScript, Tailwind and Vite assets independently.
FROM node:24-bookworm-slim AS frontend-build
WORKDIR /var/www/html
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production PHP-FPM image: no Node runtime and no development dependencies.
FROM php-base AS runtime
ENV APP_ENV=production \
    APP_DEBUG=false
WORKDIR /var/www/html
COPY --from=composer-build --chown=www-data:www-data /var/www/html /var/www/html
COPY --from=frontend-build --chown=www-data:www-data /var/www/html/public/build /var/www/html/public/build
RUN mkdir -p storage/framework/cache/data storage/framework/sessions \
    storage/framework/views storage/logs storage/app/public bootstrap/cache \
    && ln -sfn ../storage/app/public public/storage \
    && chown -R www-data:www-data storage bootstrap/cache
EXPOSE 9000
CMD ["php-fpm"]

# Nginx image carries the public files built with the same application revision.
FROM nginx:1.28-alpine AS nginx-runtime
COPY --from=runtime /var/www/html/public /var/www/html/public
COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
