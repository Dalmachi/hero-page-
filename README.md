# Capsule Portfolio

An interactive gachapon (capsule-toy) machine built with three.js. Turn the handle (or let **Auto** play) and a capsule drops out, opens, and reveals a project card with a looping, silent preview video.

## Projects

| Project | Video | Link |
|---|---|---|
| El Museo del Barrio | `assets/videos/el-museo-del-barrio.mp4` | /gallery/el-museo-del-barrio |
| La Roche Posay | `assets/videos/la-roche-posay.mp4` | /gallery/la-roche-posay |
| Fuerte | `assets/videos/fuerte.mp4` | /gallery/fuerte-typeface |
| The Pet Fashion King | `assets/videos/the-pet-fashion-king.mp4` | /gallery/the-pet-fashion-king |

## Structure

```
index.html            the whole page (HTML, CSS, JS)
assets/videos/        480×480 H.264 MP4s, no audio track
assets/posters/       still frame shown while each video loads
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. The site goes live at `https://<username>.github.io/<repo>/` within a minute or two.

## Editing

- **Projects:** edit the `projects` array in `index.html` (title, category, year, video, poster, link, capsule color).
- **Card fonts:** titles use Inter Medium, with the last word in Alegreya Italic (`titleHtml` and the `.info h2` / `.alt` styles).
- **Videos:** keep them square and silent. To prepare a new one:

  ```
  ffmpeg -i input.mp4 -an -vf "crop='min(iw,ih)':'min(iw,ih)',scale=480:480,fps=30,format=yuv420p" \
    -c:v libx264 -crf 25 -movflags +faststart assets/videos/name.mp4
  ```

Dependencies (three.js r128, Google Fonts) load from CDNs; there is no build step.
