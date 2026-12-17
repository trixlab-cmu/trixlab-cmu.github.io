# TRIX Lab website

Source for https://trixlab-cmu.github.io (plain HTML/CSS, served by GitHub Pages from `main`).

- `index.html` – home page (full-screen intro)
- `projects.html` – projects, grouped by year
- `about.html` – about the lab + lab members
- `style.css` – shared styles
- `images/carousel/` – photos for the rotating carousel on the home page (4:3)
- `images/projects/<short-name>/` – a project's thumbnail (thumb.jpg, 16:9), hero figure and video
- `images/people/` – headshots (square)

To add a project or person, copy an existing block in the HTML (instructions are in comments at the top of each page).

Preview locally: `python3 -m http.server 8000`, then open http://localhost:8000
