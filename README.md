# PolySun Thread — Sewing Thread, High Tenacity & Bag Closing Thread

English B2B product website for JIANGYIN POLYSUN CO., LTD, based on the three core product lines of www.polysunthread.com:

- **Sewing Thread** — 24 products
- **High Tenacity Sewing Thread** — 37 products
- **Industrial Bag Closing Thread** — 22 products

83 products in total, each with specifications, applications and locally hosted product photos.

Live URL: https://polysunyang.github.io/sewingthread/

## Structure

- `index.html` — Home (hero carousel with one representative photo per product line)
- `products.html` — Full catalog with category filter and search
- `product.html?id=...` — Product detail rendered from `js/products-data.js`
- `about.html`, `news.html`, `contact.html` — Company, news and inquiry pages
- `js/products-data.js` — Product catalog data
- `js/main.js` — Shared header (with categorized product dropdown), footer and rendering
- `js/seo.js` — Canonical, Open Graph, Twitter Card and JSON-LD structured data
- `sitemap.xml`, `robots.txt` — SEO files

Static HTML/CSS/JS, no build step. Deployed from the `main` branch root on GitHub Pages.
