# pantherwatch.net

Source for the PantherWatch website. It is plain HTML and CSS, so there is nothing to build: GitHub Pages serves the files as they are.

## Files

| File | What it is |
|---|---|
| `index.html` | Home page |
| `reports.html` | List of reports |
| `about.html` | About PantherWatch and how it works |
| `contact.html` | Contact details |
| `404.html` | Page shown for broken links |
| `assets/css/style.css` | All the styling (colours are at the top) |
| `assets/img/` | Logos, favicon and the social-media preview image |
| `reports/` | Put report PDFs here |
| `CNAME` | Tells GitHub Pages to use pantherwatch.net. Do not delete it |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publishing a new report

1. Upload the PDF to the `reports` folder, for example `reports/gaming-threat-landscape-q1-2027.pdf`.
2. Open `reports.html`, copy the block between `REPORT:` and `END REPORT`, paste it above the last one and change the text and PDF link.
3. Update the "Latest report" box on `index.html`.
4. Commit. The site updates within a minute or two.

## Placeholders to replace

Search all files for `REPLACE_WITH_EMAIL` and `REPLACE_WITH_X_HANDLE`.
