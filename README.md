# dwg

A browser viewer for DWG files. Everything runs in `index.html`; drawings are not uploaded anywhere.

Open `index.html` in a current browser. An internet connection is needed to load
[acad-ts](https://github.com/node-projects/acad-ts) (MIT) from jsDelivr.

1. Open a DWG file and choose one layout (or Model).
2. Data the layout does not use is purged.
3. Show or hide layers. Select a layer to list its objects, and an object to zoom to it.
4. **Save DXF** keeps the result. Open that file again to restore the layout and hidden layers.

## Deploy to GitHub Pages

`.github/workflows/pages.yml` publishes `index.html` on every push to `main`.

1. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
2. Merge to `main`, or run **Deploy to GitHub Pages** from the **Actions** tab.

A private repository needs a paid GitHub plan for Pages. The published page and its source code are
normally visible to anyone with the address.

## Limits of this version

- Unsupported objects are skipped and listed at the bottom of the window.
- For a paper layout with viewports, all of model space is kept (not yet trimmed to the viewports).
- Viewports are drawn as top views with rectangular clipping.
- Patterned hatches show as outlines. Fonts and linetypes are approximated.
- Saved DXF files are meant for this app: hidden layers are recorded in a comment, not in the layer table.
