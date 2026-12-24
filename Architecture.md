# Architecture

A static repository: 170 template folders next to a small Jekyll page that lists them.

## Folder structure

```text
<template-name>/    one folder per template, with its own HTML, CSS, scripts and pictures
README.md           the list of all templates, also the home page of the site
_config.yml         title, theme and address of the site
_data/pages.json    page title, description and picture replacements
_layouts/           default.html, the layout of the list
assets/             preview pictures
a11y/               accessibility panel
```

## How the site is served


- Branch `master`, served by GitHub Pages with Jekyll (`jekyll-theme-midnight` in [`_config.yml`](https://github.com/dawidolko/Website-Templates/blob/master/_config.yml), a custom [`_layouts/default.html`](https://github.com/dawidolko/Website-Templates/tree/master/_layouts) and page metadata in [`_data/pages.json`](https://github.com/dawidolko/Website-Templates/blob/master/_data/pages.json)).
- The root page is the README; template folders are plain static files.
- [`CNAME`](https://github.com/dawidolko/Website-Templates/blob/master/CNAME) holds `templateswebsite.dawidolko.pl`. There is no GitHub Actions workflow.
- Preview images live in `assets/`; an accessibility panel is in `a11y/`.

## Key decisions

- **No shared code.** A template never reaches outside its folder, so it can be copied on its own.
- **The README is the home page.** The list exists once and cannot differ between GitHub and the website.
