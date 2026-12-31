# qpulses.com

Company website for **Quantum Pulse LLC** — a venture builder that creates and
grows products and companies across industries, with AI at the core of each one.
Its first live product is the Quantum Pulse AI personal-stylist app.

## Hosting

Static site served by **GitHub Pages** from the `main` branch.
The custom domain `qpulses.com` is set in the `CNAME` file.

## Local preview

```bash
python3 -m http.server 8080 --bind 127.0.0.1
# open http://127.0.0.1:8080
```

## Structure

- `index.html` — single-page site (styles inline, no build step)
- `CNAME` — custom domain for GitHub Pages
