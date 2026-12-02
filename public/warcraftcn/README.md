# warcraftcn/

The site's design system: [warcraftcn-ui](https://github.com/TheOrcDev/warcraftcn-ui)
(MIT), vendored as static assets so the pages keep this repo's zero-build,
zero-CPU architecture — `public/` is served straight from Cloudflare's asset
layer, so the "copy, paste, customize" library becomes copy-paste-vendor here.

- `warcraft.css` — the library's shared stylesheet, vendored from
  `components/ui/warcraftcn/styles/warcraft.css` at the commit recorded in its
  header, with asset URLs localized to `/warcraftcn/assets/` and sections for
  unvendored images dropped. Untouched otherwise.
- `wc.css` — the React/Tailwind components written out as plain CSS
  (`.wc-btn`, `.wc-input`, `.wc-card`, …), each mapped to its upstream TSX in
  the header comment. Neutral theming: the default gold/amber variants, no
  faction styling. Pages use these classes directly.
- `assets/` — the frame textures (`*.webp`), the two neutral checkbox bitmaps,
  and the four faction cursors (`cursors/*.cur`) copied verbatim. The site
  applies the human gauntlet (`body class="wc-page wc-human-cursor"`); swap
  the faction class for the orc/elf/undead hands.

## Re-vendoring

```sh
git clone --depth 1 https://github.com/TheOrcDev/warcraftcn-ui /tmp/warcraftcn-ui
# copy assets/ + re-sync warcraft.css from components/ui/warcraftcn/styles/,
# rewrite https://warcraftcn.com/warcraftcn/ and ../assets/ to
# /warcraftcn/assets/, drop sections whose assets were not copied, and update
# the commit hash in the header.
```

Then diff against the previous copy: everything in `warcraft.css` must keep
matching upstream except the URL rewrites and the dropped sections, so the
vendor stays honest.
