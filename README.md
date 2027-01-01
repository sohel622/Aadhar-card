# Photo Viewer

A single-file HTML page that shows the picture kept in the `images` folder on a
plain white background. Zoom out, zoom in, and tap **1:1** to see the picture
at its real pixel size.

## Where the picture goes

```
Aadhar-card/
├── index.html          <- the whole page (single file)
└── images/
    └── any-name.png    <- put your picture here, any name works
```

The page finds the picture by itself: it reads the `images` folder through the
GitHub API and shows the image file inside it. `.png`, `.jpg`, `.jpeg`, `.webp`,
`.gif`, `.avif` and `.bmp` are all accepted.

- If there is a file named `photo.*`, that one is used first.
- Otherwise the first image by name is used.
- No renaming and no editing of `index.html` is needed when you add or swap a picture.

## How to use

- Scroll wheel / pinch with two fingers -> zoom
- Drag -> pan while zoomed in
- Double tap (or double click) -> switch between fit and 1:1 real size
- Buttons at the bottom: **−** / **+** / **Fit** / **1:1**

## Open it

Open `index.html` in a browser, or turn on GitHub Pages for this repo
(Settings -> Pages -> Deploy from branch: `main`, folder `/ (root)`).
