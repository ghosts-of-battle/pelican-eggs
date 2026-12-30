# Pelican eggs

[Pelican](https://pelican.dev) eggs by Ghosts of Battle: an Arma 3 server, voice
servers for Arma 3 mods, and internet radio stations.

## Eggs

| Egg | What it runs | Import URL |
|---|---|---|
| [Arma 3](#arma-3) | Arma 3 dedicated server with Workshop mods | [egg-arma3.json](https://raw.githubusercontent.com/ghosts-of-battle/pelican-eggs/main/arma3/egg-arma3.json) |
| [JMSB Voice (LiveKit)](livekit-voice/README.md) | LiveKit voice server for the JMSB mod | [egg-livekit-voice.json](https://raw.githubusercontent.com/ghosts-of-battle/pelican-eggs/main/livekit-voice/egg-livekit-voice.json) |
| [JMSB Voice (Mumble)](mumble-voice/README.md) | Mumble voice server for the JMSB mod | [egg-mumble-voice.json](https://raw.githubusercontent.com/ghosts-of-battle/pelican-eggs/main/mumble-voice/egg-mumble-voice.json) |
| [TFRS Voice Server](#tfrs-voice-server) | Voice relay for Task Force Radio Standalone | [egg-tfrs-voice-server.json](https://raw.githubusercontent.com/ghosts-of-battle/pelican-eggs/main/tfrs-voice-server/egg-tfrs-voice-server.json) |
| [Radio station (TinyIce)](tinyice-radio/README.md) | Internet radio station with AutoDJ and live DJs | [egg-tinyice-radio.json](https://raw.githubusercontent.com/ghosts-of-battle/pelican-eggs/main/tinyice-radio/egg-tinyice-radio.json) |

[radio-proxy](radio-proxy/README.md) is not an egg. It runs on the node and
gives each radio station its own domain name with HTTPS.

## Install an egg

1. Copy the egg's import URL from the table.
2. In Pelican's admin area, open **Eggs**, choose **Import** and paste the URL.
3. Create a server with the egg. Its README, or the section below, lists the
   settings it needs.

## Arma 3

- Needs a real Steam account to download the server. It does not have to own
  Arma 3, but Steam Guard must be off. Use a separate account: the password is
  stored in plain text.
- For mods, export a modlist from the Arma 3 Launcher and upload it as
  `modlist.html`.
- Mods download in batches, 5 per Steam login by default, to avoid Steam's
  login rate limit. Change it with **Mods Per Batch**.
- A new server starts with the `server.cfg` and `basic.cfg` in
  [egg-arma3-config](arma3/egg-arma3-config).

The default image is `yonvclaw/arma3-batched:latest`. Batching is our addition;
the upstream image can be picked instead.

## TFRS Voice Server

Voice relay for
[Task Force Radio Standalone](https://github.com/ltsammy/task-force-radio-standalone).
It needs one UDP allocation, the primary.

Set **Server password**; left empty, anyone can connect. Then, on the Arma
server, put this server's address, port and password in
`@task_force_radio/userconfig/tfar_voice.hpp`:

- `TFAR_Voice_ServerHost`
- `TFAR_Voice_ServerPort`
- `TFAR_Voice_ServerPassword`

## Images

Every egg but Arma 3 has its Dockerfile in its folder. The images are on Docker
Hub under [yonvclaw](https://hub.docker.com/u/yonvclaw).

## Credits and license

The Arma 3 egg is a modified version of the one by David Wolfe (Red-Thirten).

The files here are under the [MIT License](LICENSE). The software the eggs run
has its own licenses.
