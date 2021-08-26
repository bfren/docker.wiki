# bfren Docker Ecosystem

All these instructions assume a working knowledge of Docker, including Docker Compose.

## Base Images

### [Alpine S6](alpine-s6) - [source](https://github.com/bfren/docker-alpine-s6)

This is the base image for the ecosystem, containing [Alpine Linux](https://github.com/alpinelinux/docker-alpine) installed with the [S6 Overlay](https://github.com/just-containers/s6-overlay).  Simple instructions can be found here - otherwise see their documentation for additional support.

### [ASP.NET](asp-net) - [source](https://github.com/bfren/docker-aspnet)

This comes pre-installed with the .NET and [ASP.NET](https://dotnet.microsoft.com/apps/aspnet) runtimes.  Version numbers match the release of the .NET framework.

### [ClamAV](clamav) - [source](https://github.com/bfren/docker-clamav)

This tiny image comes pre-installed with [ClamAV](https://www.clamav.net), set up to run in daemon mode over the default port (3310).

### [MariaDB](mariadb) - [source](https://github.com/bfren/docker-mariadb)

This image includes the latest stable release of [MariaDB](https://mariadb.org), with a built-in backup script that runs three times a day.

### [Nginx](nginx) - [source](https://github.com/bfren/docker-nginx)

[Nginx](https://nginx.org/en/) is a super-lightweight and powerful web server.  This base image is designed to be used behind a reverse proxy, as it only exposes port 80 and has no SSL support built-in.

### [Nginx PHP](nginx-php) - [source](https://github.com/bfren/docker-nginx-php)

Here is where Nginx starts to get interesting.  [PHP](https://php.net) runs in FPM mode - simply add your PHP files to the `/www` volume and connect.

### [Nginx Proxy](nginx-proxy) - [source](https://github.com/bfren/docker-nginx-proxy)

The most advanced of the images so far, this is a fully-automated (yet also fully customisable) reverse proxy image.  Simply define your primary domain names and aliases in two bash arrays, and the image does the rest: creating all the Nginx configuration files necessary to serve files over HTTPS, and then using [getssl](https://github.com/srvrco/getssl) to request certificates from [Lets Encrypt](https://letsencrypt.org).

### [Redis](redis) - [source](https://github.com/bfren/docker-redis)

[Redis](https://github.com/docker-library/redis) is a fast caching application.  This uses the latest version, on the latest Alpine, with a custom healthcheck baked in to let you know whether or not it's healthy.

## Application Images

### [FreeScout](freescout) - [source](https://github.com/bfren/docker-freescout)

Based on the Nginx PHP image, this comes with the latest version of [FreeScout](https://freescout.net).  All PHP dependencies come pre-installed.

### [WordPress](wordpress) - [source](https://github.com/bfren/docker-wordpress)

Based on the Nginx PHP image, this automatically installs the latest version of [WordPress](https://wordpress.org) for the specified locale.  All PHP dependencies come pre-installed.
