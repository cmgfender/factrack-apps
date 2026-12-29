# Factrack for Umbrel, Home Assistant and Portainer

[Factrack](https://github.com/cmgfender/factrack-server) adds trivia to the movies and shows you own, as a subtitle track that plays in Plex, Jellyfin or Emby. This repo lets you install it from the app store on your own server.

After installing, open Factrack, follow the setup and set a password. Until you do, anyone on your network can change its settings.

## Umbrel

In the App Store, open the menu, choose **Community App Stores** and add:

```
https://github.com/cmgfender/factrack-apps
```

Factrack looks in Umbrel's Downloads folder.

## Home Assistant

In the app store (called the add-on store in older versions), open the menu, choose **Repositories** and add:

```
https://github.com/cmgfender/factrack-apps
```

Factrack looks in Home Assistant's media folder.

## Portainer

In **Settings**, set the **App Templates** URL to:

```
https://raw.githubusercontent.com/cmgfender/factrack-apps/main/portainer/templates.json
```

This replaces the templates you see now. To keep them, copy the Factrack entry into your own template file. Change `/srv/media` to the folder your media server plays from before you deploy.

## Runtipi

Runtipi has its own store: [factrack-runtipi](https://github.com/cmgfender/factrack-runtipi).

## Help

These listings are new. If an install fails, [open an issue](https://github.com/cmgfender/factrack-server/issues) and name your system and its version.
