# internationalgirls.pt

Website of the International Girls association, built with [Hugo](https://gohugo.io) (extended, v0.152.2) and published to GitHub Pages by `.github/workflows/pages.yml` on every push to `main`.

## Run locally

```sh
hugo server
```

Open http://localhost:1313. `hugo --gc --minify` produces the production build in `public/`.

## Editing content

| What | Where |
|---|---|
| Home text | `content/_index.md` |
| Quem somos (intro, founder, áreas de atuação) | `content/quem-somos/index.md` |
| Junta-te a nós | `content/junta-te-a-nos.md` |
| Hero images, logo | `assets/images/` |

**New project:** create `content/projetos/<slug>/index.md` with a `title`, a `weight` (sets the order) and an `imageAlt`, then drop the photo next to it as `foto.jpg`. It appears as a card on `/projetos/` and gets its own page at `/projetos/<slug>/`. A project without a photo shows the logo instead. Extra photos go in a `galeria/` folder inside the project and are shown as a gallery on its page.

**New testimonial:** create `content/testemunhos/<slug>/index.md` with a `title` (the person's name) and a `weight`. It gets a card on `/testemunhos/` and its own page. A portrait (`foto.png` or `foto.jpg`) is optional; without one the card shows the person's initials.

## English version

The site is bilingual: Portuguese at `/` and English under `/en/`. Every Portuguese file has an English twin next to it with `.en` before the extension (`index.md` → `index.en.md`, `_index.md` → `_index.en.md`, `junta-te-a-nos.md` → `junta-te-a-nos.en.md`). The twin shares the photos in the same folder. When you add or change a project or testimonial, update both files; a page without an `.en` twin simply has no English version, and the PT/EN button on it leads to the English home page.

English page addresses are set in `hugo.toml` (`/en/projects/`, `/en/testimonials/`) and by `slug` in the front matter (`/en/about-us/`, `/en/join-us/`). Menu names are in `hugo.toml`; buttons and labels are in `i18n/pt.toml` and `i18n/en.toml`.

Colours, fonts and layout live in `assets/css/main.css` (it is inlined into every page at build time).

Hugo resizes and converts photos to WebP at build time. Large originals are fine, but shrinking them to about 2400px before committing keeps the repository small.

**Sign-up form:** put the Google Form link in the shortcode in `content/junta-te-a-nos.md`:

```
{{< googleform src="https://docs.google.com/forms/d/e/<form-id>/viewform" >}}
```

Use the full `docs.google.com/forms/...` link. Short `forms.gle` links cannot be embedded.
