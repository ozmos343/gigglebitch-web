# gigglebitch — glitch layer composer

the web ide for gigglebitch: a glitch layer composer. stack image filters
into layers, preview them live, save and share `.glitch` presets. the name
is giGLebITCH — the GL from giggle + ITCH from bitch spell glitch. yes,
that is the whole etymology. no, there is not a more dignified one coming.

live: https://glitch.casuconsulto.click

## files
- `index.html` — the ide (stream parser, per-layer preview, blocks +
  aliases support)
- `presets/` — shipped `.glitch` presets (78)
- `build-presets.py` — preset build script
- `test-frontend-dsl.mjs` — frontend dsl tests

the engine behind it lives in `gigglebitch-core`
(https://github.com/ozmos343/gigglebitch-core) and the api in
`gigglebitch` — this repo is the web frontend only. the face, not the
organs.

## config

- api base: `?api=<url>` in the page url wins, else
  `window.GIGGLE_API_URL` if set before the page loads, else the live
  api at `https://api.casuconsulto.click`.
- `VERCEL_SCOPE` — fossil. it was the vercel scope in the old direct
  deploy line (default `ozmos`); the driver owns that now.

## deploy

static site, no build step. deploys go through the deployment driver,
preview-first — no direct vercel cli, no hand-staged copy sets:

    ~/workspace/deploy-budget/driver/deploy.py gigglebitch --channel preview --what ... --verified ...
    ~/workspace/deploy-budget/driver/deploy.py gigglebitch --what ... --why-prod ... --verified ...

preview lands at glitch.preview.casuconsulto.click; prod is
glitch.casuconsulto.click. a deploy counts as successful only when the
driver-minted token is observed live at `/.deploy-token` on the
deployed surface — a green command with no token is a rumor.

note the source_dir wrinkle: the registry entry for slug
`gigglebitch` points at `~/workspace/vercel-apps/gigglebitch`, not
this repo clone. the driver deploys that tree; this repo and the
deploy source are two copies that have to be kept honest with each
other. one-time setup, for the record: the subdomain points at the
project via a porkbun CNAME to the per-domain `vercel-dns-017.com`
target.
