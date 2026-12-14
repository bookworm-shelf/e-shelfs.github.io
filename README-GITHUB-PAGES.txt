E-SHELF — BOOK SPINE SCANNER (GITHUB PAGES + VERCEL BACKEND)

FILES
- index.html: put this in the ROOT of your GitHub Pages repository.
- api/recognize.js: backend file; deploy this folder to Vercel (not GitHub Pages).
- package.json and vercel.json: Vercel backend configuration.

IMPORTANT
GitHub Pages only hosts the website files. It cannot run api/recognize.js. The scanner needs a separate backend deployment. Do not upload an OpenAI API key into index.html or any public GitHub file.

STEP 1 — PUBLISH THE WEBSITE ON GITHUB PAGES
1. Replace your repository's old index.html with this new index.html.
2. Commit the change and wait for GitHub Pages to update.

STEP 2 — DEPLOY THE BACKEND ON VERCEL
1. Create a separate folder/repository containing api/recognize.js, package.json and vercel.json (the api folder must remain a folder).
2. Import that backend repository/folder into Vercel and deploy it.
3. In Vercel Project Settings > Environment Variables, add:
   OPENAI_API_KEY = your secret API key
   E_SHELF_ORIGIN = your exact GitHub Pages website origin, e.g. https://YOUR-USERNAME.github.io
   Optional: OPENAI_VISION_MODEL = gpt-4.1-mini
4. Save the variables and redeploy the Vercel project.
5. Your backend URL will look like https://YOUR-PROJECT.vercel.app/api/recognize

STEP 3 — CONNECT THE WEBSITE TO THE BACKEND
1. Open index.html in your GitHub repository.
2. Find this line:
   var AI_API_URL="https://YOUR-VERCEL-BACKEND.vercel.app/api/recognize";
3. Replace the example address with your real Vercel backend URL.
4. Commit the change and wait for GitHub Pages to update.

TEST
- Open the GitHub Pages website using HTTPS.
- Open a cabinet and choose Scan Book Spine.
- Point the camera at ONE book's spine, not its front cover. Keep the whole spine visible, upright, well lit and in focus.
- The AI will read the spine and search Open Library. Check the result before adding it.

TROUBLESHOOTING
- “Failed to fetch”: check the Vercel URL in AI_API_URL and the E_SHELF_ORIGIN value. The origin must match the website origin exactly (no trailing slash or page path).
- “AI backend is missing OPENAI_API_KEY”: add the key to Vercel Environment Variables and redeploy.
- 404: make sure api/recognize.js is inside the backend project’s api folder and redeploy.
- 429: the API provider may have reached a usage limit.
- Wrong or unreadable title: retake a clear photo of the spine only.

SECURITY AND COST
The API key stays in Vercel, not in the HTML. OpenAI API usage is separate from a ChatGPT subscription and may incur charges. Ask a parent/guardian to help with account and billing setup. Add rate limits before sharing the public scanner widely. Tell users that photos are sent to the configured AI provider for recognition.
