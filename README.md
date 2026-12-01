## creekX: live video on your own server

Take live video in from OBS, browsers, encoders and IP cameras, and deliver it in real time with
WebRTC, LL-HLS and HLS. Record, restream and run 24/7 channels. No per-viewer fees; your video
never leaves your server.

**creekX Lite**, free forever, on an Ubuntu 24.04 server:

```bash
curl -fsSL https://creekx.io/get-lite.sh | sudo bash
```

Or try it on your laptop with Docker:

```bash
docker run -d --name creekx -p 8080:80 -p 1935:1935 -p 8189:8189/udp -p 8189:8189/tcp \
  -v creekx:/var/lib/creekx ghcr.io/creekx-io/creekx-lite
```

**creekX Pro**, 14-day trial of every feature: `curl -fsSL https://creekx.io/get.sh | sudo bash`

[Website](https://creekx.io) · [Docs](https://creekx.io/docs/) · [Get started](https://github.com/creekx-io/creekx-live-streaming-server) · [Docker](https://github.com/creekx-io/creekx-live-streaming-server/blob/main/docs/docker.md) · hello@creekx.io
