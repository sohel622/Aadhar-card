# Photo Viewer

A single-file HTML page that shows one picture on a plain white background.
Zoom out, zoom in, and tap **1:1** to see the picture at its real pixel size.

## Where the picture goes

```
Aadhar-card/
├── index.html          <- the whole page (single file)
└── images/
    └── photo.jpg       <- put your picture here
```

Replace `images/photo.jpg` with your own picture, keeping the same file name.
If you use a different name, change the `src` of `<img id="photo">` in `index.html`.

## How to use

- Scroll wheel / pinch with two fingers -> zoom
- Drag -> pan while zoomed in
- Double tap (or double click) -> switch between fit and 1:1 real size
- Buttons at the bottom: **−** / **+** / **Fit** / **1:1**

## Open it

Open `index.html` in a browser, or turn on GitHub Pages for this repo
(Settings -> Pages -> Deploy from branch: `main`, folder `/ (root)`).
