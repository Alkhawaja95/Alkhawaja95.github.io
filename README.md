# Abdalla Alkhawaja — Personal Website

An industry-focused personal portfolio built with [Quarto](https://quarto.org/) and published with GitHub Pages.

## Project structure

- `index.qmd` — homepage text, experience, publications, and featured content
- `connect.qmd` — email and social-profile links
- `projects/index.qmd` — published projects overview
- `projects/_case-study-template.qmd` — reusable project-page template
- `news/index.qmd` — news archive
- `news/_news-template.qmd` — reusable news-item template
- `_quarto.yml` — site metadata and navigation
- `styles.scss` — colors, typography, spacing, cards, and responsive styles
- `assets/cv/abdalla-alkhawaja-resume.pdf` — downloadable résumé
- `assets/images/` — profile, project, and social-sharing images

Do not edit files in `_site/`; Quarto regenerates that directory.

## Edit website text

Open the relevant `.qmd` source file in a text editor. Most ordinary paragraphs and headings use Markdown:

```markdown
## Section heading

Paragraph text goes here.

[Link label](https://example.com)
```

Important editing locations:

- Change the homepage introduction, experience, publication cards, or news introduction in `index.qmd`.
- Change account URLs or introductory text in `connect.qmd`. Keep each icon's `aria-label` accurate.
- Change navigation labels or destinations under `website.navbar` in `_quarto.yml`.
- Add a professional update by copying `news/_news-template.qmd` to `news/YYYY-MM-DD-short-title/index.qmd`, then editing its YAML fields and body.
- Add a case study by copying `projects/_case-study-template.qmd` into a new project directory.
- Keep an unfinished case study in `_index.qmd` with `draft: true`. Rename it to `index.qmd` and add its link only when it is ready to publish.
- Replace `assets/cv/abdalla-alkhawaja-resume.pdf` to update the résumé download. Keep the same filename so existing links continue to work.

Text between the opening and closing `---` lines is YAML metadata. Preserve its indentation and put quotation marks around values containing punctuation.

## Micromamba and Quarto

Micromamba is installed at `~/.local/bin/micromamba`, and Quarto is installed in the `personal-website` environment under `~/.micromamba`.

The most reliable commands use those paths directly and do not require shell initialization:

```bash
"$HOME/.local/bin/micromamba" run \
  --root-prefix "$HOME/.micromamba" \
  --name personal-website \
  quarto --version
```

If `micromamba: command not found` appears, either run it with the full path above or reload the zsh login configuration:

```bash
source "$HOME/.zprofile"
command -v micromamba
```

This Mac uses zsh, so `.zprofile` or `.zshrc` is relevant; `.bashrc` is only used by interactive Bash shells. The PATH entry already exists in `.zprofile`, so adding another copy to `.bashrc` is unnecessary.

To enable `micromamba activate personal-website` in future zsh sessions, initialize its shell integration once, then restart the shell:

```bash
"$HOME/.local/bin/micromamba" shell init \
  --shell zsh \
  --root-prefix "$HOME/.micromamba"
exec zsh
micromamba activate personal-website
```

Shell initialization is optional when using `micromamba run`.

## Preview on localhost

From the repository root, run:

```bash
"$HOME/.local/bin/micromamba" run \
  --root-prefix "$HOME/.micromamba" \
  --name personal-website \
  quarto preview --host 127.0.0.1 --port 4200
```

Open <http://127.0.0.1:4200/>. Quarto watches the source files and refreshes the preview after saved changes. Press `Control-C` in the terminal to stop the server.

If the environment is already activated, the shorter command is:

```bash
quarto preview --host 127.0.0.1 --port 4200
```

## Render the website

Create a production build with:

```bash
"$HOME/.local/bin/micromamba" run \
  --root-prefix "$HOME/.micromamba" \
  --name personal-website \
  quarto render
```

The generated site is written to `_site/`.

The `project.render` list in `_quarto.yml` includes `**/*.qmd` before excluding `test_website/**`. Keep the inclusion pattern: an exclusion-only list produces an empty site without an `index.html`, even when Quarto reports success.

To inspect that exact build locally, serve it from the repository root:

```bash
python3 -m http.server 8000 --directory _site
```

Then open <http://127.0.0.1:8000/> and press `Control-C` when finished.

## Generated files and cleanup

The following are local or generated artifacts and should not be committed:

- `_site/` — rendered website
- `.quarto/` and `_freeze/` — Quarto caches
- `.Rproj.user/`, `.Rhistory`, and `*.Rproj` — RStudio state
- `.DS_Store` — macOS Finder metadata

They are covered by `.gitignore`. If a fresh rebuild is needed, delete only `_site/` and `.quarto/` from the repository root, then run `quarto render` again. Never delete the source `.qmd`, `assets/`, `news/`, or `projects/` directories.

## Deployment

The workflow in `.github/workflows/publish.yml` renders the project and deploys `_site/` to GitHub Pages whenever `main` is updated. In the GitHub repository settings, set **Pages → Source** to **GitHub Actions**.

The workflow verifies that the homepage and résumé exist before uploading the site. If Pages is set to **Deploy from a branch**, GitHub also runs a separate deployment of the unrendered source; switch the source to **GitHub Actions** so only the Quarto workflow publishes the site.

The intended repository name is `Alkhawaja95.github.io`, which publishes at <https://alkhawaja95.github.io>.
