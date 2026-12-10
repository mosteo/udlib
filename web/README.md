# UnexpecteDevelopments' website

One static page, `index.html`, presenting every app: Historias
interactivas (Etpa, a name never shown), Birradar, SanLo, Pilares and
Coldsleep. No build step and nothing fetched from elsewhere: the page,
its inline style and script, and `icons/`.

- **Languages:** Spanish, English and Esperanto, all in the markup
  (`.tr` holds one `<span lang>` per language; CSS shows the one in
  `<html data-lang>`). Spanish shows without the script; with it, the
  language is `?lang=`, then the last one picked, then the browser's,
  then English. A new text needs its three spans.
- **Apps:** none is on Google Play's open testing or production yet,
  so each badge (`.soon`) invites to its closed test instead: it
  opens the testers' Google Form (below).
  When one opens, its badge becomes a link to
  `https://play.google.com/store/apps/details?id=<package>`.
  One that can be tried on the web already has a link to it beside
  the badge (`.try`): Birradar, at https://birradar.poiu.bid/.
- **Testers:** the last card, with no app of its own, invites to
  the closed tests of all of them: its button opens a Google Form
  (https://forms.gle/wkSk2WW2ubibxopEA) that collects the email, to
  paste into the one email list the apps' closed tracks share. Its
  icon is Material Symbols' `group_add`, inline.
- **Icons:** each app's 512 px Play or web icon, at 256 px through
  pngquant. Sources: `etpa/art/play-icon-512.png` (as `stories.png`),
  `birradar/app/web/icons/Icon-512.png`,
  `coldsleep/output/imagegen/android/playstore-icon-512.png`,
  `sanlo/sanlo/app/web/icons/Icon-512.png` and
  `sanlo/pilares/app/web/icons/Icon-512.png`.
- **Served** by GitHub Pages at https://apps.poiu.bid, deployed by
  `.github/workflows/pages.yml` on each push to `web/`. The domain is
  in the repo's Pages settings, not in a CNAME file (Actions
  deployments ignore one).
- **DNS** (Cloudflare, zone poiu.bid):
  - `apps` is a CNAME to `mosteo.github.io`, DNS only: GitHub makes
    its certificate, and Cloudflare's blocks in Spain during football
    don't reach it.
  - `unexpectedevelopments` is a proxied A to 192.0.2.1, never
    reached: a Redirect Rule in the zone sends it to
    `https://apps.poiu.bid` with the path. GitHub Pages serves one
    custom domain only.
