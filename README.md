# Unbonded Archive

An open, bilingual (English and Nepali) archive of research on bonded labour in Nepal and life after abolition. It covers the Kamaiya, Haliya, Haruwa-Charuwa and Kamlari systems.

**Live site: [unbondedarchive.org](https://unbondedarchive.org/)**

## What it offers

Evidence on bonded labour in Nepal is scattered across journal articles, NGO and government reports, theses and laws. The archive records what each source studied and how, and links to the original.

- A searchable catalogue of sources, with method, place, sample and findings
- A timeline of abolition and policy
- A district map linked to the records
- A full interface in English and Nepali

This is a curated collection, not a systematic review. The map shows where evidence exists, not how common bonded labour is.

## Run it locally

Requires Node.js 22.

```bash
npm ci
npm run dev
```

`npm run build` writes the production site to `dist/`. Pushes to `main` deploy to GitHub Pages.

## Where things are

| Path | Contents |
| :-- | :-- |
| `data/sources.js` | Source catalogue |
| `data/CORRECTIONS.md` | Public log of additions and corrections |
| `src/` | Site code (React, TypeScript) |
| `src/i18n/locales/` | English and Nepali text |
| `scripts/prerender.mjs` | Builds static pages after the Vite build |

## Cite

The catalogue is shared under CC BY 4.0. Citation details are in [`CITATION.cff`](CITATION.cff). For a substantive claim, cite the original source that the catalogue points to.

## Credits

Founded and led by [Shubham Upreti](https://shubhamupreti.com.np). It began with student researchers in the Uunchai Summer Mentorship Program.
