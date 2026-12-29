`mogi-logo.png` is the Mogi logo with the 2026-12-24 mark: the fold is one full turquoise shape, `#00F5D4`, and the rest
is navy, `#03071E`. It is copied from E-D-E-A/edea-mortgage, branch `claude/logo-turquoise`, file
`apps/advisor-web/src/assets/mogi-logo.png`.
The logo never flips in RTL. On a navy surface it sits on a white chip.

`mogi-course-*.svg` and `mogi-course-favicon-*.png` are the course logo (2026-10-24): the Mogi mark
(the 2026-12-24 shape and colours), an open book under it, and the course name in Heebo 700, converted to outlines. The sign-in page and
the tab icon use them, so they are listed in `isPublicPath` (netlify/edge-functions/lib/auth.ts).

The install prompt and the home-screen icon (`manifest.webmanifest`, `mogi-course-app-*.png`, `mogi-course-apple-touch-180.png`)
use opaque white tiles, because a transparent icon disappears on a dark install sheet. The manifest and these icons are
also in `isPublicPath`, since the browser fetches them without the session cookie.
