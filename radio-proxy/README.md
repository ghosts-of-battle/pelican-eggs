# Domains for the radio stations

Gives each [radio station](../tinyice-radio/README.md) its own name with HTTPS.
Every station has its own port; this is stock Caddy on ports 80 and 443,
sending each name to its station. It gets and renews the certificates itself.

It runs on the node, not in Pelican: Pelican allows no allocation below port
1024.

## 1. Check ports 80 and 443 (node, as root)

```
ss -ltnp '( sport = :80 or sport = :443 )'
grep authenticator /etc/letsencrypt/renewal/*.conf
```

- The first must list nothing. If nginx or Apache is there, do not start this
  one: add the stations to that web server instead.
- If the second says `standalone`, certbot needs port 80 for the Wings
  certificate, and its renewal will fail once Caddy has the port. Move that
  certificate to a DNS check first.

Both ports must also be open in the firewall, the host's included.

## 2. DNS

At djyonv.com's DNS, an A record for each station:

| Type | Name | Value |
|---|---|---|
| A | `station1` | `172.93.101.237` |

Or one record named `*` for all of them. Leave the existing `@` and `www`
records alone: they are the website.

## 3. Start it (node, as root)

Copy this folder to `/opt/radio-proxy`, put your stations in `conf/Caddyfile`,
then:

```
cd /opt/radio-proxy
docker compose up -d
docker compose logs -f
```

Set DNS first. Let's Encrypt limits how often a name may fail.

## Adding a station

1. Make the server in Pelican with its **Domain** set, e.g.
   `station2.djyonv.com`, and note its allocation.
2. Add its DNS record (not needed with `*`).
3. Add to `conf/Caddyfile`:

   ```
   station2.djyonv.com {
   	import station 172.93.101.237:8011
   }
   ```

4. Load it. Nobody listening is cut off:

   ```
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```

DJs do not go through here. They connect to the same name on the station's own
port.
