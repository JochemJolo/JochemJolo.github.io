# Robotica (Frontend-examen)

Mijn examen van Frontend. De site staat live op:
https://jochemjolo.github.io/

## Lokaal draaien

Open `index.html` in de browser, of start een lokale server:

```bash
python -m http.server 8000
```

De styles staan in `css/style.css` (bron: `css/style.sass`), de instellingen in `js/config.js`.

## Responsive

Getest met headless Chrome op 320, 360, 375, 768, 1024 en 1440 px breed
(en 640x360 landschap). De screenshots staan in `Test Results/na-fix/`.

| Breedte | Productgrid | Horizontale overflow | Content vs. footer |
| --- | --- | --- | --- |
| 320 px | 2 kolommen | nee | geen overlap |
| 360 px | 2 kolommen | nee | geen overlap |
| 375 px | 2 kolommen | nee | geen overlap |
| 768 px | 3 kolommen | nee | geen overlap |
| 1024 px | 5 kolommen | nee | geen overlap |
| 1440 px | 5 kaarten, volle breedte | nee | geen overlap |

Op geen enkele breedte ontstaat een horizontale scrollbar. De product-dialoog
past op 375 px en is met muis en toetsenbord te openen.

Wat is aangepast:

- Productgrid: van 6 vaste kolommen naar `auto-fit` (2 kolommen op mobiel,
  3 op tablet, 5 op desktop). Geen horizontale overflow meer.
- Productkaarten zijn nu knoppen: met muis én toetsenbord te openen, met
  donkere tekst op lichtgrijs (contrast was 1,49:1).
- Contactformulier: echte `input`-velden, labels, validatie en het past
  binnen het scherm.
- Home heeft een echte `h1`/`h2`-structuur.
- Navigatie: op 360 px en smaller kleinere tussenruimte en 11px-labels, zodat
  "Products" niet meer buiten de knop valt.

## SEO

- `robots.txt` met de juiste sitemap-URL.
- `sitemap.xml` met de echte URL en een `lastmod`.
- Paginatitel: "Robotica | Robots en robotica-kits kopen" (40 tekens).
- `lang="nl"`, `<meta name="robots">` (typo gefixt), canonieke URL, `<h1>` en `<main>`.
- Meta description in het Nederlands.
- Canonical en sitemap wijzen nu allebei naar `https://jochemjolo.github.io/`.
  De canonical stond op `/Frontend-Examen/`, een oude versie van de site in een
  ander repository; daardoor zou Google de verkeerde pagina indexeren.
- De titel staat alleen nog in de HTML; `js/main.js` overschreef hem niet meer.
- Favicon toegevoegd (voorkomt een 404 en een lagere Best Practices-score).

Resultaten (Lighthouse 12.8.2, dezelfde mobiele emulatie als het lab-deel van
PageSpeed Insights):

| | Performance | Accessibility | Best Practices | SEO |
| --- | --- | --- | --- | --- |
| Mobiel | 100 | 100 | 96 | 100 |
| Desktop | 99 | 100 | 100 | 100 |

Mobiel: FCP 0,9 s, LCP 0,9 s, TBT 50 ms, CLS 0, Speed Index 1,0 s.
Desktop: FCP 0,8 s, LCP 0,8 s, TBT 30 ms, CLS 0.

De enige aftrek (mobiel) is `image-size-responsive`: het logo is 70 x 47 pixels
en wordt op 70 CSS-pixels getoond, dus op schermen met een hoge pixeldichtheid
is het niet scherp. Met een logo van minimaal 105 x 71 (bijvoorbeeld 140 x 94
of een SVG) komt ook mobiel Best Practices op 100.

- PageSpeed Insights: velddata (CrUX) nog invullen met een eigen screenshot.
- Google Search Console: sitemap ingediend, indexering na deploy controleren.

Advies voor de vindbaarheid: de site heeft nu één indexeerbare URL. De
producten en het contactformulier zijn JavaScript-views met `href="#"`, dus
Google ziet alleen de homepage. Geef de onderdelen eigen URL's (of voeg
productpagina's toe), werk de sitemap bij en vraag daarna indexering aan in
Search Console.
