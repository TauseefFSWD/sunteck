# Sunteck: 2 BHK Flats in Mira Road (preview build)

Static build, no build step.

Deploy: drag this folder onto https://app.netlify.com/drop, or connect the repo with publish directory `.`

Open `index.html` directly (double-click) for a quick look, or after deploy use `/residential/2-bhk-flats-in-mira-road`. Both are the same page.

- `residential/2-bhk-flats-in-mira-road.html`: the page
- `images/`: project images and floor plans taken from sunteckindia.com
- `netlify.toml`, `_redirects`: pretty URLs, no trailing slash, noindex on the preview
- `404.html`: shown for links to other Sunteck pages, which are not in this preview

The preview is set to noindex. Remove the robots meta tag, `robots.txt` and the X-Robots-Tag header only when this goes live on sunteckindia.com.
