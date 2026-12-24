# Rakshit Dadarwal — Quarto website starter

This is a STAGING starter, not a fully migrated website. There are deliberately no images or publication entries copied from the original site. Replace all marked placeholders and review the public biography before launch.

## Local preview

1. Install Quarto from https://quarto.org/docs/get-started/
2. Open a terminal in this folder.
3. Run `quarto preview` and open the local address it prints.
4. Change `index.qmd` or any page; preview updates automatically.
5. Run `quarto render` to produce the `_site/` folder.

## Publish on a staging GitHub repo

1. Create a NEW public GitHub repository, e.g. `rakshit-website-quarto`.
2. Initialize the repository and push these source files to `main`.
3. In repository Settings > Pages, choose `GitHub Actions` as build/deploy source.
4. In Actions, verify the `Publish Quarto Website` workflow succeeds.
5. Open `https://YOUR_USERNAME.github.io/rakshit-website-quarto/`.
6. DO NOT set a custom domain on the staging repo. Keep your live site untouched.

## Before production

- Back up original repo and GitHub Pages settings; document DNS records.
- Audit all live URLs and choose whether to maintain each URL directly.
- Replace starter content; use licensed/own images; update publications and CV.
- Test internal links and mobile views.
- If changing from project-page staging URL to a custom domain, use Quarto relative links or project links; check paths on both.
- Only then plan the switch on the existing live Pages repository or its replacement.

## Git commands (in this folder)

```bash
git init
git add .
git commit -m "Initial Quarto website prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rakshit-website-next.git
git push -u origin main
```
