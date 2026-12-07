# Loose Records

A Spotify-style music page with a screen-printed poster look. Songs play through YouTube's official embedded player.

## Features
- Grid of song sleeves with generated overprint art
- Play, pause, next, previous, shuffle, seek and volume
- Search your crate
- Paste any YouTube or YouTube Music link to add a song (saved in your browser)

## Run it
YouTube blocks its player on pages opened straight from a file, so serve the folder:

```
python3 -m http.server
```

Then open http://localhost:8000

## Host it free
Push this repo to GitHub, then go to Settings > Pages, choose the `main` branch and the root folder, and save. Your page goes live at `https://YOUR-USERNAME.github.io/loose-records/`.

## Ads
The player is YouTube's own embed, so ads follow your YouTube account. Signed in to YouTube Premium in the same browser, it should play without ads.
