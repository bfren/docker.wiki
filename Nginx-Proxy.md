# Nginx Proxy

[Nginx](https://nginx.org) is a powerful web server, often used as a reverse proxy.

This image is designed to enable fast and simple setup of a reverse proxy server, with support for HTTPS (via [Let's Encrypt](https://letsencrypt.org)) and [getssl](https://github.com/srvrco/getssl).

All you need to to is create a configuration file, and this image will do the rest.

## Contents

- [Packages](#packages)
- [Getting Started](#getting-started)

## Packages

As well as `nginx`, the package comes with `bash`, `curl`, `gomplate`, and `openssl`.

## Getting Started

### 1. Volumes

There are two important volumes you need to map:

```bash
/ssl    # SSL configuration and certificates
/sites  # Nginx configuration for each site being proxied
```

If you need to customise your Nginx configuration I suggest mapping `/sites` to a filesystem directory.  `/ssl` is less important so you could use a docker volume.

### 2. Network

The first thing you need to do is create a proxy network so the proxy container can direct traffic to the correct container:

`$ docker network create proxy-net`

You don't have to call it 'proxy-net' but I will for the rest of this tutorial.

Each of the containers you are proxying needs to be added to that network, e.g. (if you are using docker compose):

```bash
version: "3.8"

services:
  wordpress:
    ...
    networks:
      proxy-net


networks:
  proxy-net:
    external:
      name: proxy-net
```

### 3. SSL configuration

Next we create the configuration file.  This assumes you already have other containers set up and running.  There is a sample configuration file called `ssl-conf-sample.sh`.  It is a simple bash script with two arrays:

```bash
DOMAINS  # associative array - key: primary domain name, value: upstream server
ALIASES  # associative array - key: primary domain name, value: space-separated list of alias domain names
```

The following assumes you are setting up two sites, which point to running containers named 'wordpress' (running over port 8080) and 'aspnet' (running over port 5000):

```bash
#!/bin/bash

DOMAINS["example.com"]="http://wordpress:8080"
ALIASES["example.com"]="www.example.com blog.example.com"

DOMAINS["contoso.com"]="http://aspnet:5000"
ALIASES["contoso.com"]="www.contoso.com ww2.contoso.com ww3.contoso.com"
```

Call that file `conf.sh` and save it into the mapped `/ssl` volume.

### 4. Docker configuration

Now you are ready to start the image.  Here is a docker compose file to get you going:

```bash
version: "3.8"

services:
  proxy:
    image: bfren/nginx-proxy
    container_name: proxy
    restart: unless-stopped
    environment:
      - PROXY_LETS_ENCRYPT_EMAIL=test@example.com # replace this with yours!
    volumes:
      - ./ssl:/ssl
      - ./sites:/sites
    networks:
      - proxy-net

networks:
  proxy-net:
    external:
      name: proxy-net
```

There are more environment variables available - for example `PROXY_LETS_ENCRYPT_LIVE` which will actually return certificates - by default the image will use the staging server, and I recommend doing this until your configuration is working, or you might hit rate limits and end up not being able to get your certificates.

### 5. Starting up

Now you are ready to start: run `docker-compose up -d && docker logs -f proxy`.  This command will pull the image, run it in detached mode, and then immediately load and follow the docker log so you can see what's going on.
