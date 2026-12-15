# zhengtian-xia.github.io

Personal academic website of Zhengtian Xia, built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT licence) and hosted on GitHub Pages.

Live site: https://zhengtian-xia.github.io

## Where the content lives

| Page | File |
|---|---|
| About (home) | `_pages/about.md` |
| Research | `_pages/research.md` |
| Teaching | `_pages/teaching.md` |
| Presentations | `_pages/talks.md` |
| Professional experience | `_pages/experience.md` |
| CV | `_pages/cv.md` |
| Impressum & Datenschutz | `_pages/impressum.md` |
| Sidebar (name, links, photo) | `_config.yml` → `author:` |
| Menu | `_data/navigation.yml` |
| Photo | `images/profile.png` (square, about 400×400) |
| Downloadable files (e.g. CV PDF) | `files/` → served at `/files/<name>` |

## Publishing

Every push to `master` (or `main`) builds and deploys the site through `.github/workflows/jekyll.yml`.
In the repository settings, **Settings → Pages → Build and deployment → Source** must be set to **GitHub Actions**.
