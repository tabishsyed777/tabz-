# Tabish Syed — Portfolio

Personal portfolio website showcasing AI/ML projects, engineering work, and journal articles.

## Contents

- `index.html` / `main.html` — Main portfolio landing pages
- `project-*.html` — Individual project case studies
- `journal-*.html` — Technical journal posts
- `portfolio-single-*.html` — Portfolio detail pages
- `light/` — Light theme variant
- `css/`, `js/`, `images/` — Static assets and styles
- `Tabish_Syed_Resume.pdf` — Resume

## Local Preview

Open `index.html` directly in a browser, or serve locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["tabz-"]
    root --> n0["light/ (191 files): Light-theme site variant"]
    root --> n1["css/ (120 files): Stylesheets"]
    root --> n2["images/ (57 files): Images"]
    root --> n3["js/ (23 files): Client-side scripts"]
    root --> n4[".vscode/ (1 files): Project file"]
    root --> n5["index.html: Web application entry page"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `tabz-` |
| **Status** | Active repository |
| **Files (tracked scope)** | 412 |
| **Primary Languages** | SCSS (190), JavaScript (46), HTML (28), CSS (27) |
| **Tests** | None detected |
| **CI / Workflows** | Not configured |
| **License** | Not specified |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `.vscode/` | Directory | 1 | Project directory |
| `css/` | Directory | 120 | Stylesheets |
| `images/` | Directory | 57 | Images and screenshots |
| `js/` | Directory | 23 | Client-side scripts |
| `light/` | Directory | 191 | Light-theme site variant |
| `.gitignore` | File | 1 | Git ignore rules |
| `index.html` | File | 1 | Web application entry page |
| `journal-chatbots.html` | File | 1 | HTML page / interface |
| `journal-clean-data.html` | File | 1 | HTML page / interface |
| `journal-data-annotation.html` | File | 1 | HTML page / interface |
| `journal-ml-vs-deep-learning.html` | File | 1 | HTML page / interface |
| `journal-prompt-engineering.html` | File | 1 | HTML page / interface |
| `main.html` | File | 1 | HTML page / interface |
| `portfolio-single-1.html` | File | 1 | HTML page / interface |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Local preview** | `python3 -m http.server 8000` |
