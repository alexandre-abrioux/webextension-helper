FROM php:8.6.1-fpm-alpine3.25

WORKDIR /usr/src/app/
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"
COPY security.ini "$PHP_INI_DIR/conf.d/zz-security.ini"
