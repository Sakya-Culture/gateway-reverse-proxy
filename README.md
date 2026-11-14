# gateway-reverse-proxy
Reverse proxy to route traffic when deploying cinekwok and farflunginfo together

## Adding or changing a site

Each site is one file in `config/templates/` and its settings in
`docker-compose.yml`. To put a change live on the server:

    git pull && docker compose up -d

## Certificates

Sites with a bought certificate read it from `ssl/`. Sites listed in the
certbot service's `CERT_HOSTS` get a free Let's Encrypt certificate by
themselves: the domain's A record must point at this server, and the site's
template must serve `/.well-known/acme-challenge/` on port 80 and read its
certificate from `/etc/letsencrypt/live/<host>/` through a variable (see
`marketplace-radar.conf.template`). `docker compose logs certbot` shows what
happened. The certificates live in `letsencrypt/`, which is not in git.
