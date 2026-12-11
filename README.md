# vps-edge

Caddy in front of every site on the VPS. It owns ports 80 and 443, gets and renews each domain's Let's Encrypt certificate, redirects HTTP to HTTPS, and passes requests to each site's web container over the external Docker network `edge`.

| Domain                | Goes to                                   |
| --------------------- | ----------------------------------------- |
| `georally.world`      | `georally-web` (georally-game, its nginx) |
| `www.georally.world`  | redirects to `https://georally.world`     |
| `exam.georally.world` | `exam-web` (exam-simulator, its nginx)    |

Certificates live in the `data` volume. Losing it means asking Let's Encrypt again, which limits repeated requests for the same names.

## Setup on a new server

```bash
docker network create edge
git clone <repo> vps-edge && cd vps-edge
docker compose up -d
```

Each domain's DNS has to point at the server before Caddy can get its certificate; until then Caddy keeps retrying and logs why. A site whose container isn't running answers 502.

## Adding a site

1. Point the domain's DNS at the server.
2. In the site's Compose file, its web container joins the network with a name of its own, and publishes no port:

   ```yaml
   networks:
     default:
     edge:
       aliases:
         - <site>-web

   networks:
     edge:
       external: true
   ```

3. Its nginx has three settings for running behind the edge: it trusts the `X-Forwarded-For` the edge sets (`set_real_ip_from` the private ranges, `real_ip_header X-Forwarded-For`), so rate limits see real clients; `gzip_proxied any`, because the edge's `Via` header otherwise turns compression off; and `absolute_redirect off`, because it sees plain HTTP and would otherwise redirect browsers to `http://`.
4. Add a block to the `Caddyfile` and reload without dropping connections:

   ```bash
   git pull
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```

## Logs

```bash
docker compose logs caddy --since 1h
```
