# eleazar-site

A static personal site: `index.html`, `style.css`, `img/`, and `media/` (four short looping simulation clips, about 1.4 MB with posters). It has no build step and no dependencies.

## Preview locally

```bash
cd ~/Downloads/eleazar-site && python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages (theeleazarasase.github.io)

1. On GitHub, signed in as `theeleazarasase`, create a **public** repository named exactly `theeleazarasase.github.io`. Leave it empty, with no README.
2. Push this folder to that repository:

   ```bash
   cd ~/Downloads/eleazar-site
   git init -b main
   git add index.html style.css favicon.svg cv.pdf img media README.md
   git commit -m "Personal site"
   git remote add origin https://github.com/theeleazarasase/theeleazarasase.github.io.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`.
4. After a minute or two the site is live at https://theeleazarasase.github.io.

To update the site, edit the files, then `git commit -am "Update"` and `git push`.

## Before you publish

- **Do not add the CV PDF as it is.** The PDF in `Recommender_Packet` includes your phone number. Export a public version that shows only your email, LinkedIn, and GitHub, save it as `cv.pdf`, and add a link to it in the CV section.
- The portrait is `img/portrait.jpg`, cropped from `~/Downloads/Eleazar_Asase_Portrait.jpg`.
- The photos were re-encoded, so their EXIF data, including any GPS location, has been removed.
- **Accuracy notes for future edits.** The hydrogel gripper's response time and cycle life are model predictions; if you add them, say so. If you add the underwater gripper renders, label them "Design + simulation." Photos from the Lin lab are credited to the Lin Research Group. Leave GPA off the site.
