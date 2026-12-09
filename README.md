# gigglebitch — glitch layer composer

the web ide for gigglebitch: a glitch layer composer. stack image filters
into layers, preview them live, save and share `.glitch` presets. the name
is giGLebITCH — the GL from giggle + ITCH from bitch spell glitch.

live: https://glitch.casuconsulto.click

## files
- `index.html` — the ide (stream parser, per-layer preview, blocks +
  aliases support)
- `presets/` — shipped `.glitch` presets (78)
- `build-presets.py` — preset build script
- `test-frontend-dsl.mjs` — frontend dsl tests

the engine behind it lives in `gigglebitch-core`
(https://github.com/ozmos343/gigglebitch-core) and the api in
`gigglebitch` — this repo is the web frontend only.

## config

- api base: `?api=<url>` in the page url wins, else
  `window.GIGGLE_API_URL` if set before the page loads, else the live
  api at `https://api.casuconsulto.click`.
- `VERCEL_SCOPE` — the vercel scope in the deploy line below
  (default `ozmos`).

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ${VERCEL_SCOPE:-ozmos}

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed). then point the subdomain at the
project (porkbun CNAME to the per-domain `vercel-dns-017.com` target).
