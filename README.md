# Acme Banana Moodle theme

Acme Banana is a legacy Moodle 2.x theme with a dark, fluid layout. It uses
Moodle's theme configuration system to map page types to PHP layouts, load
subsystem-specific CSS, and provide left and right block regions.

## Features

- Fluid three-column layout for standard pages
- Separate layouts for the front page, reports, and embedded content
- Left and right block regions
- Moodle custom menu support
- Dark visual styles for courses, blocks, calendars, and other Moodle areas
- Masonry-based positioning for course boxes on the front page

## Repository structure

```text
config.php                  Theme manifest and layout mapping
version.php                 Moodle plugin metadata
layout/                     PHP templates for Moodle page types
style/                      Theme stylesheets
javascript/                 Theme JavaScript
lang/en/                    English language strings
pix/                        Theme images and icons
pix_core/                   Legacy Moodle core image overrides
```

## Main entry points

### `config.php`

This is the central theme configuration. It declares the theme name, inherits
Moodle's `base` theme, defines stylesheet loading order, maps page layouts to
PHP templates, and registers block regions.

The configured layouts include `base`, `standard`, `course`,
`coursecategory`, `incourse`, `frontpage`, `admin`, `mydashboard`,
`mypublic`, `login`, `popup`, `embedded`, `maintenance`, `print`,
`redirect`, and `report`.

### `layout/general.php`

The primary template for most pages. It renders the header, custom menu,
navbar, main content region, optional left block region, optional right block
region, and footer.

### `layout/frontpage.php`

The site-home template. It adds page metadata and initializes Masonry for
elements with the `.coursebox` selector.

### `layout/report.php`

A specialized report template with a full-width report content area and an
left block region.

### `layout/embedded.php`

A minimal template for embedded and redirect contexts. It renders only Moodle's
main content and standard head/end-of-body output.

## Stylesheets

Stylesheets are loaded in the order declared in `config.php`.

- `pagelayout.css` defines block-region positioning and the three-column geometry.
- `core.css` defines global typography and the header, navbar, forms, and footer.
- `blocks.css` styles Moodle block components.
- `course.css` styles courses and category lists.
- `admin.css`, `calendar.css`, `grade.css`, `message.css`, `question.css`, and
  `user.css` cover their corresponding Moodle areas.
- `custommenu.css` styles the custom menu.
- `editor.css` is loaded as the editor stylesheet.

## JavaScript

`javascript/masonry.js` contains jQuery Masonry 2.1.06. The front-page template
expects this plugin to arrange `.coursebox` elements.

Legacy compatibility note: `layout/frontpage.php` loads
`javascript/jquery.masonry.min.js`, but this repository provides
`javascript/masonry.js`. The reference should be updated to match the actual
filename if the front page Masonry behavior is required.

## Installation

This repository is a Moodle theme plugin directory. Place it under Moodle's
theme directory with the component name `acmebanana`, for example:

```text
theme/acmebanana/
```

Then purge Moodle caches or run the theme upgrade process from Moodle.
`version.php` declares component `theme_acmebanana` and requires Moodle plugin
version `2010112400`.

## Suggested reading path

1. `config.php` — theme registration and page-layout routing
2. `layout/general.php` — main page structure
3. `layout/frontpage.php` — site-home customization
4. `style/pagelayout.css` — region and column geometry
5. `style/core.css` — global visual design
6. `style/blocks.css` and `style/course.css` — important content components

## License

This project is licensed under the GNU General Public License v3 or later.
