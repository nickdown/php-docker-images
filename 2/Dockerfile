FROM php:8.4-fpm-trixie AS base
LABEL org.opencontainers.image.source="https://github.com/nickdown/php-docker-images"

# Require the November 2026 PHP security release or later.
RUN set -eux; \
    dpkg --compare-versions "$(php -r 'echo PHP_VERSION;')" ge 8.4.28

# Debian backports the nginx fixes in DSA-6642-1 and DSA-6677-1.
RUN set -eux; \
    apt-get update -o APT::Update::Error-Mode=any; \
    apt-get install -y git unzip curl libsqlite3-dev libzip-dev zip gnupg nginx supervisor cron; \
    dpkg --compare-versions "$(dpkg-query -W -f='${Version}' nginx)" ge '1.26.3-3+deb13u12'

# Install Node.js 22.x from NodeSource
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y nodejs

RUN pecl install --onlyreqdeps --force redis \
&& rm -rf /tmp/pear \
&& docker-php-ext-enable redis

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Create app dir and ensure logs directory exists
RUN mkdir -p /var/www/html/storage/logs && \
    chown -R www-data:www-data /var/www/html && \
    chmod -R 775 /var/www/html/storage

# Copy Nginx config
COPY nginx.conf /etc/nginx/sites-available/default

# Copy Supervisor config
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf

# Set up cron
COPY cron /etc/cron.d/cron
RUN chmod 0644 /etc/cron.d/cron && \
    crontab /etc/cron.d/cron && \
    touch /var/www/html/storage/logs/scheduler.log && \
    chown www-data:www-data /var/www/html/storage/logs/scheduler.log

RUN nginx -t && php-fpm -t

# Entrypoint runs supervisor (which manages php-fpm + nginx + cron)
CMD ["/usr/bin/supervisord", "-c", "/etc/supervisor/supervisord.conf"]
