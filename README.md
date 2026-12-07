# Asif Hussain — Portfolio

Static portfolio website (single `index.html`, no build step).

## Upload to GitHub and publish
1. Create a new repository on github.com (for example `portfolio`).
2. Click **Add file > Upload files** and drag in everything inside this folder (`index.html`, `assets/`, `.nojekyll`, `README.md`). Commit.
3. Go to **Settings > Pages**, set **Source** to "Deploy from a branch", choose branch `main` and folder `/ (root)`, then Save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/portfolio/`.

## Edit your content
Open `index.html` and look for the block that starts with `/* ===== EDIT HERE`.

- **Email:** set `CONFIG.email` to your address. The contact form then opens the visitor's mail app.
- **Project images:** put your files in `assets/projects/` and, in the `PROJECTS` list, add a `src` to the image, for example `images:[{src:"assets/projects/logo-1.jpg",ratio:"1/1"}]`. Ratios supported: `4/5`, `1/1`, `16/9`, `9/16`. The sample artwork is used until you do this.
- **Project link:** every project opens `BEHANCE`. To send one project to its own Behance page, add `url:"https://www.behance.net/gallery/..."` to that project.
- **Profile photo:** replace `assets/about.jpg` (4:5 portrait works best).
- **Experience, skills, tools:** edit `JOBS`, `SK1`, `SK2`, `TOOLS` and `IND` in the same block.
- Portfolio deployment update
