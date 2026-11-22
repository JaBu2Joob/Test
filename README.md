# Film Negative Converter

A single-file static web page that turns a photo of a film negative into a positive image, inside the browser.

## Use

1. Open `index.html` in a browser, or serve this folder from any static host.
2. Choose a photo of a negative.
3. Press **Convert**. The page inverts the RGB channels and adds a light contrast boost.

No image is uploaded; all work happens locally in the browser.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript in one file |
| `README.md` | This note |
| `.gitignore` | Local, editor and OS files that stay out of git |
| `LICENSE` | MIT license |

## Limits

- Inversion plus a fixed 1.2x contrast boost only. No per-channel film correction and no white balance.
- Photos are processed at full resolution on the main thread, so the page can pause for a moment on large files.
