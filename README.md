# Imtiaz Ali — Portfolio

A modern, animated Software Engineer / DevOps portfolio with a Unix terminal-green palette, interactive bash-style terminal, CI/CD pipeline strip, and open-source project showcase.

## Run locally

From this folder, run:

```bash
python -m http.server 8088
```

Then open <http://localhost:8088>.

## Connect the contact form (Formspree)

1. Create a free account at <https://formspree.io> and create a new form.
2. Copy your form endpoint URL (it looks like `https://formspree.io/f/abcdwxyz`).
3. Open `index.html`, find `const FORMSPREE_ENDPOINT = "";` near the top of the `<script>` block, and paste your endpoint between the quotes.
4. Submit a test message — the first submission triggers a confirmation email from Formspree to activate delivery.

Until an endpoint is set, the form never fakes a send: it validates input and directs visitors to your GitHub.

## Optional additions later

- Email and LinkedIn buttons in the Contact section.
- Download CV button (place your PDF in this folder).
- Live demo URLs on project cards.

## Deploy

Static site — works on GitHub Pages, Vercel, or Netlify with no build step.
