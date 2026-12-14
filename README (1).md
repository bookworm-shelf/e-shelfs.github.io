# 📚 E-Shelf — Your little library

A cozy digital bookshelf that runs entirely in the browser. It is a single static file (`index.html`), so there is nothing to build or install.

## What it does
- Make **cabinets** and choose a **wood type** inspired by Minecraft planks (Oak, Spruce, Birch, Jungle, Acacia, Dark Oak, Mangrove, Sakura, Bamboo, Pale Oak, Crimson, Warped). The ivy leaves change to match the wood.
- **Add books by hand** (✎ Add by hand), drag them to rearrange, open one to see its details, add a real cover photo, or delete it.
- Jiggly, draggable leaves and a string of fairy lights.
- Your library is saved in your **browser's localStorage**.
- **Download backup / Restore backup** on the home screen lets you keep a copy as a `.json` file and move your library to another browser or device.

## Publish on GitHub Pages
1. Create a new repository on GitHub (for example `e-shelf`). Public is fine.
2. Upload these files to the root of the repository: `index.html` and `README.md`.
   (Use **Add file → Upload files**, drag them in, then **Commit changes**.)
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, then click **Save**.
5. Wait a minute or two. Your site will be at `https://YOUR-USERNAME.github.io/e-shelf/`.

Using the command line instead:

```bash
git init
git add index.html README.md
git commit -m "Add E-Shelf"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/e-shelf.git
git push -u origin main
```
Then turn on Pages as in step 3 and 4 above.

## Good to know (GitHub version vs the claude.ai version)
| Feature | claude.ai version | GitHub Pages version |
|---|---|---|
| Cabinets, wood types, drag to rearrange, delete, covers | yes | yes |
| Add books by hand | yes | yes |
| **Scan or upload a photo of book spines** (Claude reads the titles) | yes | **no**: it needs Claude, which a plain static site doesn't have |
| Library kept in your Claude account (follows you between devices) | yes | no: kept in this browser only |
| Download / restore backup | yes | yes |

Because the library lives in the browser, clearing site data or switching browsers or devices means starting empty. **Use Download backup now and then** and Restore backup to bring it back.

Photo scanning could be added to the GitHub version by calling an AI vision API through a small server or serverless function that you run (never put an API key directly in `index.html`, anyone could read it).

## Files
- `index.html`: the whole app (styles, scripts, wallpaper and fonts links).
- `README.md`: this file.

Fonts (Playfair Display and Lora) load from Google Fonts. Everything else, including the background pictures, is inside `index.html`.
