# Radio station (TinyIce)

Pelican egg for an internet radio station: one server is one station. It runs
[TinyIce](https://github.com/DatanoiseTV/tinyice) (Apache 2.0): web panel,
AutoDJ, live DJs and a listener page.

Image: `yonvclaw/tinyice-radio:latest`. It is the official TinyIce image,
pinned, with Pelican's way of starting.

## Ports

One allocation, the primary (TCP), for listeners, the panel and DJs. Any port
but 8081, which TinyIce uses inside the container.

## Variables

| Variable | What |
|---|---|
| Station name | Used when the station is first made. Later, change it in the panel. |
| Domain | e.g. `station1.djyonv.com`. Set it up in [radio-proxy](../radio-proxy/README.md) too. Empty: IP and port. |
| Admin password | The panel's `admin` account. Empty: left as it is; a new station gets a random one, shown once in the console. |
| DJ password | For live DJs. Empty: the same as above. |
| Max listeners | Admins only. Put back at every start. |
| AutoDJ bitrate | Used when the station is first made. Later, change it in the panel. |
| Trusted proxies | Admins only. The default fits a proxy in Docker on the same node. |

A password that is filled in is set again at every start, so changing it in the
panel only lasts until the next restart. Clear the variable to manage it there.

## Using a station

| What | Where |
|---|---|
| Listen | `https://station1.djyonv.com/live` |
| Station page | `https://station1.djyonv.com/` |
| Panel | `https://station1.djyonv.com/admin` |

**Music:** upload to the `music` folder (MP3, Ogg, FLAC or WAV), then restart,
or rescan in the panel under AutoDJ. A station with no music and no DJ is off
air: `/live` answers 404.

**Live DJs** (BUTT, Mixxx): server type Icecast 2, server
`station1.djyonv.com`, port **the station's own port** (e.g. 8010, not 443),
TLS off, user `source`, mount `/live`, the DJ password.

- New listeners hear the DJ at once. People already listening are moved over
  after about 90 seconds: TinyIce waits to be sure the DJ stays.
- When the DJ leaves, listeners go back to the AutoDJ at once.

## Good to know

- The panel's admin account can set shell commands for the AutoDJ. They run
  inside the station's container, as its user. Give customers that account only
  if you would also let them run code there.
- TinyIce serves its metrics and debug pages on port 8081 with no login. That
  port is not published, but other containers on the node's Pelican network
  can reach it. There is no setting to turn it off.
- Allow about 120 MB of disk on top of the music: TinyIce downloads a location
  database for the panel's audience map. Idle, it uses about 20 MB of memory.
- Going live from the browser (WebRTC) uses random UDP ports, so expect it not
  to work here. Use BUTT or Mixxx.

## Build

From WSL (Ubuntu), in this folder:

```
docker build -t yonvclaw/tinyice-radio:latest -t yonvclaw/tinyice-radio:v2.12.3-1 .
docker push yonvclaw/tinyice-radio:latest
docker push yonvclaw/tinyice-radio:v2.12.3-1
```

The TinyIce version is `TINYICE_VERSION` in the Dockerfile.

## Tested (2026-12-30)

Built and run as Wings does: user 988, read-only system, dropped capabilities,
512 MB. Checked: a new station with and without passwords, passwords with
quotes and spaces, wrong passwords refused, DJs refused on the AutoDJ's mount,
AutoDJ to DJ (88 seconds) and back (at once), a restart keeping the panel's
changes, and `^C`. Not yet run on a real node.
