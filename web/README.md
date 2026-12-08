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
  so each says "coming soon" instead of linking to its store page.
  When one opens, its badge becomes a link to
  `https://play.google.com/store/apps/details?id=<package>`.
- **Icons:** each app's 512 px Play or web icon, at 256 px through
  pngquant. Sources: `etpa/art/play-icon-512.png` (as `stories.png`),
  `birradar/app/web/icons/Icon-512.png`,
  `coldsleep/output/imagegen/android/playstore-icon-512.png`,
  `sanlo/sanlo/app/web/icons/Icon-512.png` and
  `sanlo/pilares/app/web/icons/Icon-512.png`.
- **Not deployed yet:** it needs a host name and a Caddy site, as the
  apps' own pages have on custos.
