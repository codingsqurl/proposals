# Build for tlc-lawn-care/

The page at `tlc-lawn-care/index.html` is styled with Tailwind CSS 4.3.5 and
daisyUI 5.8.3, compiled to the committed, minified `tlc-lawn-care/styles.css`.
GitHub Pages serves the committed files as they are. Nothing here runs at page
load.

To change the page, edit `tlc-lawn-care/index.html` or `input.css`, then:

```sh
cd build/tlc-lawn-care
npm ci
npm run build
```

The headline font is Barlow Condensed Bold (latin subset, SIL OFL 1.1, from
`@fontsource/barlow-condensed`), self-hosted in `tlc-lawn-care/fonts/`.
