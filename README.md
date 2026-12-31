# pages

Public pages served by GitHub Pages from `docs/` (deployed by
`.github/workflows/pages.yml` on every push to `main` that touches `docs/`).

| Page | URL |
| --- | --- |
| Imprint for all apps (German, English) | https://pserrer.github.io/pages/imprint.html |
| Owsley's Odyssey — privacy policy | https://pserrer.github.io/pages/privacy.html |
| Yours, — privacy policy | https://pserrer.github.io/pages/yours/privacy.html |
| Inboki — privacy policy | https://pserrer.github.io/pages/inboki/privacy.html |
| BRI Tracker — privacy policy | https://pserrer.github.io/pages/bri/privacy.html |
| Nearstead — privacy policy | https://pserrer.github.io/pages/nearstead/privacy.html |
| Stramblr — privacy policy | https://pserrer.github.io/pages/stramblr/privacy.html |
| Atlas — privacy policy | https://pserrer.github.io/pages/atlas/privacy.html |
| Family — privacy policy | https://pserrer.github.io/pages/family/privacy.html |

The Yours, policy is rendered from `src/lib/privacy-policy.ts` in
`pserrer/mail`, which is the binding text the app shows in Settings. When that
file changes, update `docs/yours/privacy.html` to match.

The Inboki policy is rendered the same way from `src/lib/privacy-policy.ts` in
`pserrer/collector`; update `docs/inboki/privacy.html` when that file changes.

The Nearstead policy follows `PRIVACY.md` and the app’s data handling in
`pserrer/nearstead`. Update `docs/nearstead/privacy.html` when either changes.

The Stramblr policy follows `PRIVACY.md` and the app’s data handling in
`pserrer/stramblr`. Update `docs/stramblr/privacy.html` when either changes.

The Atlas policy has the same text as `PRIVACY.md` in `pserrer/atlas` and follows
the app’s data handling. Update `docs/atlas/privacy.html` when either changes.

The Family policy follows `docs/privacy.md` and the app’s data handling in
`pserrer/family`, whose name is still a working title. Update
`docs/family/privacy.html` when either changes.

Every policy links to the imprint in its footer; a new app is added to the list in
`docs/imprint.html`. The Strambler homepage and the app link to it as well, so keep
its address stable.
