# Frontend-Examen

Mijn examen van Frontend. De site staat live op:
https://jochemjolo.github.io/Frontend-Examen/

## Lokaal draaien

Open `index.html` in de browser, of start een lokale server:

```bash
python -m http.server 8000
```

De styles staan in `css/style.css` (bron: `css/style.sass`), de instellingen in `js/config.js`.

## Responsive

Getest op 320, 375, 768, 1024 en 1440 px breed. De screenshots staan in
`Test Results/na-fix/`. De oude 375 px-screenshot in `Test Results/` is het
"voor"-beeld.

Wat is aangepast:

- Productgrid: van 6 vaste kolommen naar `auto-fit` (2 kolommen op mobiel,
  3 op tablet, 5 op desktop). Geen horizontale overflow meer.
- Productkaarten zijn nu knoppen: met muis én toetsenbord te openen, met
  donkere tekst op lichtgrijs (contrast was 1,49:1).
- Contactformulier: echte `input`-velden, labels, validatie en het past
  binnen het scherm.
- Home heeft een echte `h1`/`h2`-structuur.

## SEO

- `robots.txt` (het bestand heette `robot.txt`) met de juiste sitemap-URL.
- `sitemap.xml` met de echte URL en een `lastmod`.
- Paginatitel: "Robotica | Robots en robotica-kits kopen" (stond leeg in de HTML).
- `lang="nl"`, `<meta name="robots">` (typo gefixt), canonieke URL, `<h1>` en `<main>`.
- Meta description in het Nederlands.

Resultaten:

- Lighthouse lokaal na de fixes: **Accessibility 100, Best Practices 100, SEO 100**
  (performance is hier niet gemeten).
- PageSpeed Insights mobiel/desktop: **TODO invullen na deploy**.
- Google Search Console sitemap/indexering: **TODO invullen na deploy**.

## Advies voor vindbaarheid

- Gebruik één URL. `https://jochemjolo.github.io/` serveert nu een tweede
  kopie van dezelfde site. Zet daar een redirect of dezelfde canonieke URL
  neer, anders kan Google dubbele inhoud zien.
- `robots.txt` geldt alleen op de host-root (`https://jochemjolo.github.io/robots.txt`).
  Zet hetzelfde bestand in de repo `JochemJolo.github.io`, of dien de sitemap
  direct in via Search Console.
- Voeg per product gestructureerde data (Product/Offer) toe voor rich results.
- Houd titel en description per pagina uniek en dien de sitemap opnieuw in
  na grote wijzigingen.
