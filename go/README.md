# Placement links

Each folder here is one short link for a book placement. The page sends the visitor to the Drink Soberishly page on Amazon:

https://www.amazon.com/dp/B0HQFQPNTW

GitHub Pages serves `go/<slug>/index.html` at `https://drinksoberishly.com/go/<slug>/`. The same path without a trailing slash redirects to that address, then the page continues on to Amazon. Either form works.

These pages use `noindex`. The site sitemap should list only public pages, not `/go/`.

## Slugs

- bargainbooksy: https://drinksoberishly.com/go/bargainbooksy
- fussylibrarian: https://drinksoberishly.com/go/fussylibrarian
- alcoholchangeuk: https://drinksoberishly.com/go/alcoholchangeuk
- clubsoda: https://drinksoberishly.com/go/clubsoda
- sobercurator: https://drinksoberishly.com/go/sobercurator
- aftermagazine: https://drinksoberishly.com/go/aftermagazine
- tinybuddha: https://drinksoberishly.com/go/tinybuddha
- theclearhead: https://drinksoberishly.com/go/theclearhead
- thisnakedmind: https://drinksoberishly.com/go/thisnakedmind
- goodreads: https://drinksoberishly.com/go/goodreads
- booksprout: https://drinksoberishly.com/go/booksprout
- xbio: https://drinksoberishly.com/go/xbio
- substack: https://drinksoberishly.com/go/substack
- artofrecovery: https://drinksoberishly.com/go/artofrecovery
- openlysober: https://drinksoberishly.com/go/openlysober

## Add a slug

1. Copy a folder, for example `go/clubsoda`, to `go/<newslug>`.
2. Keep the new slug lowercase.
3. Copy `index.html`, then set `utm_source` in the Amazon URL to the new slug. The destination stays the same Kindle page; only the source tag changes.
4. Add the new slug to the list above.
