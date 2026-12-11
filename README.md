# Nnaemeka Otti – Portfolio

Next.js 14 (App Router, TypeScript), plain CSS, no UI libraries.

## Run locally
```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
```

## Everything editable is in `data/site.ts`
- **Hero:** main text, sub text, image (`public/images/hero.jpg`)
- **Logo:** set `site.logo` to a file in `/public` (e.g. `"/logo.png"`); empty uses the built-in N
- **Fonts:** `fonts.body` / `fonts.heading`: a file in `public/fonts` or a Google Fonts name
- **Projects:** add an image in `public/images`, import it, add an entry to `projects`
- **Contact button:** `contact.email`, label, and mode (`gmail`, `mailto` or `link`)
- **About, testimonial:** `site.about`, `site.testimonial`

## Placeholders to replace
- `contact.email` (currently hello@example.com)
- Images are cropped from screenshots – swap in the originals (keep the filenames)

## Deploy to Vercel
Push to GitHub, import at vercel.com/new, accept the defaults, Deploy.
