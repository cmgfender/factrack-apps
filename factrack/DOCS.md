# Factrack

Factrack adds a small subtitle file of facts next to each video, so the facts play in Plex, Jellyfin or Emby. Your videos are not changed.

## Set up

1. Put your movies and shows in Home Assistant's media folder, or add them as network storage with the use set to Media. Factrack sees that folder as `/media`.
2. Start Factrack and select **Open web UI**.
3. Follow the setup and set a password. Until you do, anyone on your network can change the settings.

Factrack runs as root here because Home Assistant's media folder belongs to root. It can reach only the media folder and its own data.

Settings are kept in Factrack's own data and are part of Home Assistant backups.

[First movie](https://github.com/cmgfender/factrack-server/blob/main/docs/FIRST-RUN.md) · [Help](https://github.com/cmgfender/factrack-server/issues)
