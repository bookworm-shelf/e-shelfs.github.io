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
| **Scan or upload a photo of book spines** (Claude reads the titles) | yes | **yes, after a one-time setup** with a free Gemini key or a Claude key (see below) |
| Library kept in your Claude account (follows you between devices) | yes | no: kept in this browser only |
| Download / restore backup | yes | yes |

Because the library lives in the browser, clearing site data or switching browsers or devices means starting empty. **Use Download backup now and then** and Restore backup to bring it back.

## Turning on photo scanning (GitHub version)
Scanning is done by an AI service, so the GitHub site needs an API key. You can use **Google Gemini (free)** or **Anthropic Claude (paid)**:
1. Get a key.
   - Gemini (free tier): go to https://aistudio.google.com/apikey, sign in with a Google account and tap **Create API key**.
   - Claude: create a key at https://console.anthropic.com (billed by usage, separate from a claude.ai plan).
2. Open your site, open a cabinet and tap **🔑 Scan setup**.
3. Choose the service, paste the key and tap **Save key**. Now **Scan** and **Upload** work.

What to know:
- The key is stored only in **that browser's localStorage**. Photos go straight from the browser to the service you chose, with no server in between. Don't set this up on a shared computer. **Remove** deletes the key.
- Everyone who visits your site needs their own key to scan. To let visitors scan without a key you need a small server or serverless function of your own (for example a Cloudflare Worker) that holds your key.
- Never put a key inside `index.html` or commit it to GitHub. Anyone could read it.
- Free Gemini keys have daily limits, and Google may use content sent on the free tier to improve its products.
- Models: `GEMINI_MODEL` (currently `gemini-2.5-flash`) and `MODEL` (Claude, currently `claude-sonnet-5-5`) are set near the top of the scan code in `index.html`. Change the name there if a model is retired.
- Different AIs are not equally good at drawing the box around each spine. If the cropped spine photos look wrong, the books are still added with coloured spines.

## Files
- `index.html`: the whole app (styles, scripts, wallpaper and fonts links).
- `README.md`: this file.

Fonts (Playfair Display and Lora) load from Google Fonts. Everything else, including the background pictures, is inside `index.html`.
