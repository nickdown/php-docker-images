# PHP Docker Images

The GitHub Actions workflow builds `./2` and publishes
`ghcr.io/nickdown/php-docker-images:2` and
`ghcr.io/nickdown/php-docker-images:latest` on every push to `main`.

Image `2` uses the official PHP 8.4 FPM image for Debian 13 (Trixie).
Rebuilds pick up newer PHP 8.4 releases and Debian nginx packages. The build
requires [PHP 8.4.28](https://www.php.net/releases/8_4_28.php) and Debian
nginx `1.26.3-3+deb13u12` or later, and checks both service configurations.
The Debian package includes the fixes from
[DSA-6642-1](https://security-tracker.debian.org/tracker/DSA-6642-1) and
[DSA-6677-1](https://security-tracker.debian.org/tracker/DSA-6677-1).
Use `dpkg-query -W nginx` to check the Debian package revision in a container.

To rebuild manually, open **Actions → Build and Push Docker Image → Run workflow**
and select `main`. The workflow always pulls the base image and builds without
cached layers.

After publication, pull the updated image and recreate the containers that use it.
Publishing an image does not update running containers.
