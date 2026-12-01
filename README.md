# Dynamic Resume (Dy_resume)

A LaTeX-based dynamic resume system that generates a professional PDF resume from structured data sources, with automated GitHub statistics integration.

## Overview

This project maintains a dynamic resume that pulls live data from GitHub (repository stats, commit activity, language breakdown) and renders it into a polished PDF using LaTeX. The system is designed for developers who want their resume to reflect their current open-source contributions and project portfolio automatically.

## Features

- **Automated GitHub Stats**: Fetches repository statistics, commit counts, and language breakdowns via GitHub API
- **LaTeX Rendering**: Professional typography with customizable templates
- **Dynamic Content**: Projects, skills, and experience sections update from structured JSON config
- **CI/CD Ready**: Can be integrated with GitHub Actions for automatic PDF regeneration on schedule or push
- **Single Source of Truth**: All resume data lives in `config.json` — no manual LaTeX editing needed

## Project Structure

```
Dy_resume/
├── main.tex              # LaTeX template (entry point)
├── config.json           # All resume data: projects, skills, experience, links
├── update_stats.py       # Python script to fetch GitHub stats and update config.json
├── dynamic_stats.tex     # Auto-generated LaTeX snippet with GitHub stats
├── requirements.txt      # Python dependencies (requests, etc.)
├── main.pdf              # Generated output (committed for quick preview)
└── .github/workflows/    # Optional: CI for auto-regeneration
```

## Quick Start

### Prerequisites

- **LaTeX distribution**: TeX Live (Linux), MacTeX (macOS), or MikTeX (Windows)
- **Python 3.8+** with `requests` library
- **GitHub Personal Access Token** (classic, `public_repo` scope) for stats fetching

### Installation

```bash
cd ~/Dy_resume
pip install -r requirements.txt
```

### Configuration

1. Edit `config.json` with your personal info, projects, skills, experience, and links
2. Set your GitHub username and token in `config.json` or as environment variables:
   ```bash
   export GITHUB_USERNAME=yourusername
   export GITHUB_TOKEN=ghp_xxxxxxxxxxxx
   ```

### Generate Resume

```bash
# Fetch latest GitHub stats and update config
python update_stats.py

# Compile PDF (requires LaTeX)
pdflatex main.tex
# Run 2-3 times for cross-references
pdflatex main.tex
```

Or use the Makefile if available:
```bash
make
```

## GitHub Stats Integration

The `update_stats.py` script:
1. Queries GitHub API for your public repositories
2. Calculates: total stars, forks, commits (last year), top languages
3. Generates `dynamic_stats.tex` with formatted LaTeX tables
4. Updates `config.json` with latest project metadata

Run it before compiling to refresh stats:
```bash
python update_stats.py && pdflatex main.tex
```

## Customization

- **Template**: Modify `main.tex` for layout, fonts, colors, sections
- **Data**: Edit `config.json` — all content lives here
- **Stats format**: Adjust `update_stats.py` to change which metrics are shown

## Automation (Optional)

Add a GitHub Action (`.github/workflows/resume.yml`) to regenerate the PDF on a schedule or on pushes to `config.json`:

```yaml
name: Update Resume
on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly
  workflow_dispatch:
  push:
    paths: [config.json]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup LaTeX
        uses: xu-cheng/latex-action@v3
      - name: Install Python deps
        run: pip install -r requirements.txt
      - name: Fetch stats & build
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          python update_stats.py
          pdflatex main.tex
      - name: Commit updated PDF
        run: |
          git config user.name "github-actions"
          git config user.email "actions@github.com"
          git add main.pdf
          git commit -m "chore: auto-update resume PDF" || echo "No changes"
          git push
```

## Output

The compiled `main.pdf` is a clean, professional resume suitable for:
- Job applications
- Portfolio websites (embed via PDF.js)
- Printing

## License

MIT — feel free to fork and adapt for your own resume.

---

*Generated with ❤️ using LaTeX + Python + GitHub API*