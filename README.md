# doenker.be

De website van Doenker (Tijs Vastesaeger), gebouwd met [Astro](https://astro.build).

## Structuur

- `src/pages/` : de pagina's van de site (één bestand per pagina)
- `src/layouts/Base.astro` : de gemeenschappelijke kop van elke pagina (titel, lettertypes, kleuren)
- `public/img/` : logo, streeppatroon en andere beelden

## Lokaal bekijken

```
npm install
npm run dev
```

## Publiceren

Elke wijziging op de `main`-branch wordt automatisch gebouwd en online gezet door de hosting.

## Vindbaarheid (SEO)

- **Elke pagina** gebruikt `src/layouts/Base.astro` met een eigen `title` (max. ca. 60 tekens) en `description` (max. ca. 155 tekens). Schrijf ze in de woorden die je klanten zelf zoeken, bv. "begeleiding beleidsplan Kunstendecreet".
- **Gestructureerde gegevens** (wie Doenker is, adres, contact, expertise) staan in Base.astro en komen op elke pagina.
- **Deelafbeelding** voor LinkedIn: `public/img/og-doenker.png` (1200 × 630). Een pagina kan een eigen afbeelding meegeven met `image="/img/..."`.
- **Sitemap** wordt bij elke build automatisch gemaakt (`/sitemap-index.xml`); `public/robots.txt` verwijst ernaar.
- **Doorverwijzingen** van de oude WordPress-adressen staan in `public/_redirects`. Elk doeladres daar moet bestaan vóór de livegang:
  - `/wat-ik-doe/`, `/werk/`, `/schrijfsels/`, `/tools/`, `/over/`, `/contact/`, `/privacy/`, `/rocquigny/`
  - `/werk/de40-design-museum-gent/`, `/werk/landschapstekening-circus/`
  - `/tools/begrotingstool-kunstendecreet/`
  - de schrijfsels die in `_redirects` genoemd worden (of pas de regel aan als een bericht niet meegaat)
- **Bij de livegang:** doenker.be toevoegen in Google Search Console, de sitemap indienen, en de oude adressen steekproefsgewijs testen.
