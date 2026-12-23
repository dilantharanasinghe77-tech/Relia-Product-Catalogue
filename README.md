# Relia Product Catalogue

The online product catalogue for Relia: 345 products across 27 brands, with a country
selector, filters by division, brand and category, search by name / item code / barcode,
and a downloadable PDF.

Everything runs in the browser. There is no server, no database and no build step, so it
is hosted free on GitHub Pages.

Live at: **https://dilantharanasinghe77-tech.github.io/Relia-Product-Catalogue/**

---

## Updating the site

The catalogue is `index.html` plus the `img/` folder of product pictures. To publish a new
version, replace the files that changed:

1. Open the repository on GitHub.
2. **Add file → Upload files**, then drag in the new `index.html` (and the `img/` folder if
   product pictures changed).
3. **Commit changes.**

The site updates in about a minute. **The web address never changes**, so printed QR codes
keep working.

> Uploading `index.html` on its own is enough when only product details, brands or country
> availability changed. The `img/` folder only needs re-uploading when pictures change.

---

## What each file does

| File / folder          | Purpose                                                          |
|------------------------|------------------------------------------------------------------|
| `index.html`           | The whole catalogue: product data, brand logos, country flags     |
| `img/`                 | One picture per product, named after its item code                |
| `404.html`             | Friendly page shown if someone mistypes the address               |
| `.nojekyll`            | Tells GitHub to serve the files as-is. **Required, don't delete** |
| `social-preview.png`   | The image shown when the link is shared on WhatsApp or email      |
| `icon-512.png`         | App icon when someone adds the catalogue to their home screen     |
| `apple-touch-icon.png` | The same icon, for iPhone and iPad                                |
| `favicon-32.png`       | The small icon in the browser tab                                 |

---

## Notes

- **Pictures are separate files.** Each is named after its item code, for example
  `img/DEL60234.webp`, so a single product's picture can be replaced on its own. The page
  loads only the pictures currently on screen, which keeps it fast on a phone.
- **The PDF is built on demand**, in the visitor's browser, when they tap **Download PDF**.
  It always matches whatever the catalogue currently shows, including the chosen country,
  so no PDF file is stored here.
- **Opening `index.html` straight from disk** shows the catalogue, but the PDF button may
  not work, because browsers block local files from being combined that way. On the hosted
  site it works normally.
- **Anyone can view, nobody can edit.** Visitors only read the page. Changes are made by
  uploading new files to this repository.

---

## Ordering contacts shown in the catalogue

- info@relia-me.com
- +966 12 697 0779
- Dilan: +966 53 391 1086
- Hesham: +966 54 778 1006
- www.relia-me.com
