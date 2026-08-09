# Resume Template

A Zola-based resume that renders to HTML and PDF from a single `resume.json` file.

## Prerequisites

[Nix](https://nixos.org/) with flakes enabled. All other dependencies (Zola, WeasyPrint, just, yq, inotify-tools) are managed by the flake.

## Setup

```sh
nix develop        # enter the dev shell
```

If you use [direnv](https://direnv.net/) with nix-direnv, `allow`-ing the `.envrc` will do this automatically.

## Usage

Edit `resume.json` with your data, then:

| Command        | What it does                                                    |
|----------------|-----------------------------------------------------------------|
| `just build`   | Build the static site into `public/`                            |
| `just pdf`     | Build and export a PDF (`Resume-<Name>-<commit>.pdf`)           |
| `just render`  | Build, export PDF, and open it                                  |
| `just watch`   | Re-run `just render` on every file change (live preview)        |
| `just cover-letter-pdf` | Build and export the cover letter PDF                     |
| `just cover-letter-render` | Build, export, and open the cover letter                |
| `just pdfs`    | Build and export both PDFs                                      |

## File structure

```
resume.json          # your resume data (JSON Resume schema, extended)
content/resume.md    # Zola page that points at resume.json
templates/resume.html# Tera template — controls layout and sections
static/resume.css    # stylesheet
static/images/       # decorative assets (ground track SVG)
static/fonts/        # Charter font files (used for PDF)
cover-letter.json    # cover letter data
content/cover-letter.md # Zola page that points at cover-letter.json
templates/cover-letter.html # Tera template for the cover letter
```

## Cover letter

Edit `cover-letter.json` to set the sender, recipient, subject, and paragraphs. The template
uses the same typography and ground-track motif as the CV, with print sizing for one A4 page.

## resume.json schema

Follows the [JSON Resume](https://jsonresume.org/schema/) schema with a few extras:

- `basics`, `work`, `education`, `publications`, `projects`, `awards` — standard fields
- `skills` entries accept a `level` field:
  - `"category"` — full-width section heading (e.g. *Embedded Systems Engineering*)
  - `"group"` — bold label with bullet keyword list
  - *(omitted)* — `name: keywords` inline entry

## CI

On every push to `master`, the Gitea Actions workflow (`.github/workflows/render.yaml`) builds both PDFs and uploads them as the `application-pdfs` artifact.
