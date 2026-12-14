# Gemini Code Runner

A browser-based HTML, CSS, and JavaScript playground that runs entirely on GitHub Pages.

## Run locally

Open `index.html` in a browser, or serve the repository with:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Code is executed in a sandboxed iframe and saved in the browser's local storage.

## GitHub Pages

This repository includes a Pages deployment workflow in `.github/workflows/pages.yml`. Pushes to `main` deploy the site automatically after GitHub Pages is enabled for the repository.
