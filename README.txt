Disco Divas Chelsea — site codebase
====================================

Files:
  index.html        The page markup.
  styles.css         All styling (fonts, layout, colours, vinyl-spin animation).
  assets/            Logo and vinyl record artwork used across the site.
    logo-white.png   Full-colour logo for dark backgrounds (nav, hero, footer).
    logo-black.png   Logo for light backgrounds (used in the description section).
    vinyl-white.png  White-label record graphic.
    vinyl-blue.png   Blue-label record graphic.
    dancer.png       Dancer silhouette (currently unused in this version, kept for reuse).

To preview: open index.html directly in a browser, or serve the folder with
any static file server (e.g. `python3 -m http.server` from inside this folder).

Ticket Tailor: the box office widget in the Tickets section is the exact
snippet you provided — do not edit it, or it may stop working.

Font note: headings use 'TAN St. Canard', falling back to Bungee (Google Font,
loaded via the <link> tags in index.html's <head>). TAN St. Canard is a paid
font from tan-type.com — if you buy a licence, add the .woff2 file to this
folder and update the @font-face rule at the top of styles.css with a
src: url(...) pointing to it.
