# ethanval.github.io

Personal website for Ethan Valente, live at **https://ethanval.github.io**.

Plain HTML, CSS and JavaScript with no build step. GitHub Pages serves the `main` branch as it is.

## Run it locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Structure

```
index.html        All page content (one page, sections linked by anchors)
css/style.css     Styles; theme colors are CSS variables at the top
js/main.js        Dark-mode toggle, mobile menu, scroll fade-in
assets/
  favicon.svg
  img/            Put project photos here
  Ethan_Valente_Resume.pdf   Public resume (no address or phone)
```

## TODO

- [x] **Resume PDF:** export a copy of your resume **without your street address and phone number** and save it as `assets/Ethan_Valente_Resume.pdf`. The "Download Resume" button stays hidden until the file exists.
- [x] **LinkedIn:** in `index.html`, replace the two `href="#"` on links with `class="linkedin-link"` with your LinkedIn URL. They stay hidden until you do.
- [ ] **Capital Skin job title:** add it in the Experience section if you had one.
- [ ] **Project photos:** add a photo for each project (see below).

## How to add a project

Copy one `<article class="project-card">…</article>` block inside `#projects` in `index.html` and edit it.

- **Use a photo:** replace the contents of `<div class="project-media …">` with
  `<img src="assets/img/my-project.jpg" alt="What the photo shows" />`.
  A 16:9 aspect ratio works best.
- **Add links:** uncomment the `project-links` block and fill in the URLs.
- **Change the color:** use one of the existing `media-ai`, `media-haptic` or `media-robot` gradients, or add a new one in `style.css`.

## Change colors

Edit `--accent` and the other variables at the top of `css/style.css`. The `[data-theme="dark"]` block holds the dark-mode values.
