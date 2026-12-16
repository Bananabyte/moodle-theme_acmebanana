# Architecture

Acme Banana is a presentation-layer Moodle plugin. It does not contain
application logic or database access; Moodle owns routing, page rendering,
block data, and localization, while this theme supplies configuration,
templates, styles, and a small JavaScript enhancement.

## Request flow

1. Moodle loads `config.php` for the active theme.
2. Moodle resolves the current page layout name to an entry in
   `$THEME->layouts`.
3. The selected entry chooses a PHP template under `layout/`.
4. The template renders Moodle's standard head/body markup and inserts
   `core_renderer::MAIN_CONTENT_TOKEN`.
5. Moodle's renderer fills block regions and the main content token with the
   current page's generated HTML.
6. Moodle loads the styles listed in `$THEME->sheets`, plus the editor
   stylesheet when appropriate.

## Layout model

The normal page structure is a nested floating-region layout:

```text
#page
  #page-header
  #page-content
    #region-main-box
      #region-post-box
        #region-main-wrap
          #region-main
        #region-pre
        #region-post
  #page-footer
```

The presence of `side-pre-only`, `side-post-only`, or `content-only` body
classes allows `pagelayout.css` to adjust the layout according to active block
regions. Both regions are normally available on standard, course, dashboard,
and front-page layouts; specific layout options may disable regions, navbar,
footer, custom menu, or login information.

## Front-page enhancement

The front-page template loads jQuery and calls Masonry on `#container`,
selecting `.coursebox` elements with a 32% column width. This behavior is
controlled in `layout/frontpage.php`; the vendored Masonry implementation is in
`javascript/masonry.js`.

## Theme asset conventions

- Moodle-resolved images use `[[pix:theme|imagename]]` CSS placeholders.
- Layout templates call `$OUTPUT->pix_url()` for direct favicon/theme images.
- Styles are intentionally organized by Moodle subsystem rather than by CSS
  components or build-time modules.
- `version.php` identifies the plugin and is separate from theme presentation
  code.

## Legacy constraints

This is a Moodle 2.x-era theme. It uses:

- `$THEME` arrays rather than modern theme templates or SCSS
- PHP layout templates rather than Mustache
- Legacy YUI custom-menu markup
- Direct image placeholders and plain CSS
- jQuery 1.6-era JavaScript loading

Porting to a modern Moodle version requires compatibility testing against the
target Moodle core API, layout conventions, renderer output, and CSS/JavaScript
build system. The filename mismatch in the front-page Masonry reference should
also be resolved before attempting front-page verification.
