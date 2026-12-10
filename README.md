# CA-1 Cleaning Inc. website

Homepage for CA-1 Cleaning Inc., a family-owned window cleaning and pressure washing company in San Jose, California.

- `index.html`: the whole page (HTML, CSS and JavaScript in one file)
- `images/`: photos (WebP), the logo, and the social preview image (`og-image.jpg`)
- `videos/`: the hero background video (`hero.mp4`, and `hero-mobile.mp4` for phones); the uncompressed original is kept out of Git

## Quote forms

Both quote forms email requests to Ca1cleaning@yahoo.com through [FormSubmit](https://formsubmit.co).
The first request sends an activation email to that inbox; click **Activate Form** once.
To use a different address, change `LEAD_TO` in `index.html` and the `action` on both forms.

## Deploying

Pushes to `main` deploy automatically to Vercel (https://ca-1-cleaning.vercel.app).
