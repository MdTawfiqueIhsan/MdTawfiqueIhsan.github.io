# Md. Tawfique Ihsan: personal academic website

Plain HTML + CSS + a little JavaScript. There is no build step, and GitHub Pages serves the files as they are.

| File | Page |
|---|---|
| `index.html` | About: photo, links, bio, quote, research interests, news |
| `research.html` | Publications and research projects |
| `projects.html` | Engineering design projects |
| `experience.html` | Background: tabs for experience, education, skills, references |
| `assets/style.css` | All styling. Light and dark colours are at the top (`:root` and `html.dark`) |
| `assets/site.js` | Theme toggle, mobile menu, tabs, icons |
| `assets/img/` | Images and logos |

## Editing
- **Add a news item:** copy an `<li>` in the "News and Updates" list in `index.html` (newest first).
- **Add a publication:** copy an `<article class="pub">` block in `research.html`. Add link chips like `<a class="chip" href="...">arXiv</a>`.
- **Add a job or degree:** copy an `<article class="entry">` block in `experience.html`. Put a square logo in
  `assets/img/` and use `<img class="logo fill" src="assets/img/your-logo.png" alt="...">`, or use a text tile:
  `<div class="logo text">ABC</div>`.
- **Add Google Scholar / ORCID:** uncomment the prepared links in the sidebar of `index.html`.
- **Change the accent colour:** edit `--accent` in `assets/style.css` (one value for light mode, one for dark).
- **Add a page:** copy `projects.html`, change the content, and add the link to the two nav lists
  (desktop and mobile) in every page.

The theme follows the visitor's system setting until they click the sun/moon button, and then their choice is remembered.

## Preview locally
```
python3 -m http.server 8000
```
then open http://localhost:8000.

## Deploy
The repository must be named `<account>.github.io`, where `<account>` is the GitHub user or
organization that owns it (here `MdTawfiqueIhsan.github.io`, served at https://mdtawfiqueihsan.github.io).
Push to `main`, then turn on
Settings → Pages → Source: *Deploy from a branch*, `main` / `(root)`.
