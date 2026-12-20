# Suyash Pandey - 3D Portfolio

Static site (no build step). Three.js + Theatre.js are self-hosted in /vendor, fonts in /fonts.

## Deploy
- Vercel: vercel.com/new -> drag this folder in (Framework: Other, no build command, output = root), or run `vercel --prod` here.
- Update content: open https://YOUR-SITE/#edit, change anything, Export JSON, then paste that JSON into the
  `<script type="application/json" id="cfg">` block in index.html and redeploy.
  (The editor button is hidden for visitors; the #edit URL still opens it. Edits made there only save in your own browser.)
- Add images: upload hero photo / project covers in the editor, then Export JSON (images are stripped from the export,
  so put the image files in this folder and reference them as "/photo.png" etc.).
