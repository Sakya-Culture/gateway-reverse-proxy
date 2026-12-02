# gateway-reverse-proxy
Reverse proxy to route traffic when deploying cinekwok and farflunginfo together

## Adding or changing a site

Each site is one file in `config/templates/` and its settings in
`docker-compose.yml`. To put a change live on the server:

    git pull && docker compose up -d

That restarts nginx only when its part of `docker-compose.yml` changed. nginx
renders the templates when it starts, so after a change to templates or
snippets alone, render and reload them by hand:

    docker exec nginx-proxy sh -c '/docker-entrypoint.d/20-envsubst-on-templates.sh && nginx -t && nginx -s reload'

This has no downtime. If `nginx -t` reports an error, the sites keep running on
the previous configuration; fix the template and run it again.

## Certificates

Every site has a free Let's Encrypt certificate, one per hostname, which the
certbot service obtains and renews by itself. Nothing is bought or renewed by
hand. For a new hostname:

1. Point its A record at this server.
2. Add it to the certbot service's `CERT_HOSTS`.
3. In the site's template, include `snippets/acme-challenge.conf` in the
   port-80 server and read the certificate from `/etc/letsencrypt/live/<host>/`
   through a variable (every template shows how).

nginx starts before a new hostname's certificate exists (until then only that
hostname's HTTPS fails) and uses a renewed certificate without a reload.
`docker compose logs certbot` shows failures and is empty when all is well.
The certificates live in `letsencrypt/`, which is not in git.

Wildcard certificates are not possible this way: every hostname must be listed.
