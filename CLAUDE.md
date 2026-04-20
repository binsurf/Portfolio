# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML/CSS portfolio site deployed via GitHub Pages. There is no build step, no package manager, and no JavaScript framework — all changes go directly to source files.

## Deployment

Pushing to `main` automatically triggers `.github/workflows/static.yml`, which uploads the repository as a GitHub Pages artifact and deploys it. No build or preprocessing occurs.

## File Structure

- `index.html` — Single-page portfolio with anchor-based navigation (hero, about, projects, services, skills, contact, footer)
- `styles.css` — All styling; uses flexbox for project cards and a teal (`#2a9d8f`) color scheme

## Known Issues

- `index.html` references `href="style.css"` (missing trailing 's'), but the actual file is `styles.css`. Fix this before working on styles or the CSS won't load.
- Project images (`images/mc6800.png`, `images/forest-survey.png`) are referenced but the `images/` directory does not exist yet.
- Contact links (email, GitHub, LinkedIn) and project URLs contain placeholder values.
