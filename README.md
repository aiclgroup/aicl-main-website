# AICL main website

The AICL group homepage: hero, the directory of all sister concerns, leadership and contact.

- **Repo:** `aiclhq/aicl-main-website`
- **Page:** a single static `index.html`, with no build step
- **Design tokens:** Deep Navy + Gold, mirrored from `packages/network/tokens.json` in Albar-Ai_Agency-HQ
- **Contact form:** set `data-endpoint` on `#contact-form` to the chosen form backend's URL. Until then, the form tells visitors it isn't connected.

## Preview locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.
