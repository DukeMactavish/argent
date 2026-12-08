# Argent

A private photo editor that runs entirely in your browser. Photos never leave your device.

It opens JPEG, PNG, WebP, TIFF and HEIC (where the browser supports it), and develops RAW files from
Canon (CR2), Nikon (NEF), Sony (ARW), Fujifilm (uncompressed RAF) and DNG. For Canon CR3 and compressed
RAF it opens the full-size image the camera stored inside the file.

## Put it on GitHub Pages

1. Sign in at github.com and create a new **public** repository, for example `argent`.
2. In the repository, choose **Add file → Upload files** and drag in every file from this folder
   (`index.html`, `sw.js`, `manifest.webmanifest`, the four `icon-*.png` files and this README). Commit.
3. Open **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**,
   pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/argent/`.

## Updating

Upload the new files over the old ones (at least `index.html` and `sw.js`). The next time someone opens
Argent, it fetches the new version in the background and shows **Argent has been updated** with a
Reload button. Edits in progress are kept: Argent saves them in the browser as you work.

## Installing it as an app

- **Chrome or Edge (Mac, Windows, Linux, Android):** an **Install** button appears in Argent's
  top bar, or use the install icon in the address bar.
- **Safari on Mac:** File → Add to Dock.
- **iPhone / iPad:** Share → Add to Home Screen.

Once installed it opens in its own window and works offline.

## Credits

Camera colour matrices come from the Adobe DNG Converter data as collected in the LibRaw project's
colour table.
