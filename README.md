# Photo Viewer

A single-file HTML page that shows one picture on a plain white background.
Nothing is stored in the browser — the picture link lives in the repo itself.

## Where the link goes

```
Aadhar-card/
├── index.html          <- the whole page (single file)
└── images/
    ├── link.txt        <- put your live image link here
    └── sample.png      <- a sample picture for testing
```

Open `images/link.txt` and write your live image link on a line that does not
start with `#`. The page reads the **first such line** and shows that picture.

- No link in the file -> the page is completely blank white, no buttons, nothing.
- Lines starting with `#` are comments and are ignored.
- A link must be a direct image URL: `https://.../photo.png` (a Supabase public
  link, a GitHub `raw.githubusercontent.com` link, or a relative path like
  `images/sample.png` all work).

Example line to paste into `link.txt`:

```
https://raw.githubusercontent.com/sohel622/Aadhar-card/main/images/sample.png
```

## Controls (they appear only once a picture is showing)

- Scroll wheel / pinch with two fingers -> zoom
- Drag -> pan while zoomed in
- Double tap (or double click) -> switch between fit and 1:1 real size
- Bottom bar: **−** / **+** / **Fit** / **1:1**

## Open it

Open `index.html` in a browser, or turn on GitHub Pages for this repo
(Settings -> Pages -> Deploy from branch: `main`, folder `/ (root)`).
