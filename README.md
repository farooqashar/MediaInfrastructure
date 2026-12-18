# Media Infrastructure: WBUR-FM

A Next.js site that presents a study of the WBUR-FM public radio station in Boston: a first-person (phenomenological) account of its physical infrastructure, its public record and FCC technical data, its programming schedule, and a bibliography.

Live site: https://media-infrastructure-farooqashar.vercel.app/

## Pages

| Route | Content |
| --- | --- |
| `/` | Landing page linking to the main view |
| `/Main` | Overview and conclusion, with a live WBUR audio player (Icecast stream) |
| `/Phenomenological` | Sensory/spatial account of the broadcast center, with embedded Google Maps views |
| `/PublicRecord` | Public record and ownership information |
| `/TechnicalDetails` | FCC data: station status, effective radiated power, antenna heights, license dates, facility ID, plus a Street View embed |
| `/Programming` | WBUR's broadcast schedule PDF, embedded |
| `/Bibliography` | Sources cited |

Navigation uses Material-UI breadcrumbs and buttons between pages.

## Tech stack

- Next.js (pages router), React 18
- Material-UI v4 (`@material-ui/core`, `@material-ui/icons`, `@material-ui/lab`)
- HTML5 `<audio>` and `<iframe>` embeds
- CSS Modules (`pages/app.module.css`)

## Running locally

Requires Node.js 20.9 or newer (`.nvmrc` pins 22).

```bash
npm install
npm run dev      # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

## Project structure

```
pages/     One .jsx file per route listed above, plus app.module.css
public/    Favicon and static assets
fmb.jpg    Image asset
```
