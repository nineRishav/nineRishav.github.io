# ninerishav.github.io

Personal site of Rishav Kumar: portfolio, publications, book notes and money calculators.
Live at https://ninerishav.github.io/

## Layout

```
index.html                 Home: hero, the road (timeline), publications, writing, contact
404.html                   Page shown for missing URLs
resume.pdf                 CV
favicon.ico, apple-touch-icon*.png   Browser icons (kept at the root, where browsers look for them)
robots.txt, sitemap.xml, site.webmanifest

assets/
  icons/                   favicon-32, icon-192
  img/
    projects/              Project, paper and press images used on the home page
    gallery/               Photos for the timeline slideshows
    logos/                 Organisation logos
    social/                og-card.png, the link-preview image
  video/                   Short project clips

notes/                     Writing
  index.html               Writing hub, tax game, car guess card
  psychology-of-money/     Book notes
  calculators/car/         Car on-road price and road tax calculator
  calculators/income-tax/  Income tax calculator (with its own car photos and credits)
```

Each page is a single HTML file with its own CSS and JavaScript. There is no build step: edit a file and push to `main`, and GitHub Pages publishes it.

Drafts and previews are named `preview-*.html` and are ignored by git.

## Credits

Photos are watermarked; please ask before reusing them. Third-party car photos on the income tax page are from Wikimedia Commons and are credited on the page. Logos belong to their owners and are used only to identify organisations.
