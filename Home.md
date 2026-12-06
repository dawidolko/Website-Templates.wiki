# Website Templates

A collection of 170 free static HTML templates (portfolios, business sites, blogs, shops, agencies, restaurants, education, health, real estate, photography and one-page landings), each in its own folder with its own markup, styles, scripts and images. The whole repository is published on GitHub Pages, so every template can be opened live before it is downloaded.

Live site: [templateswebsite.dawidolko.pl](https://templateswebsite.dawidolko.pl/). Each template is at `https://templateswebsite.dawidolko.pl/<folder-name>/`; the full list with links is in the [README](https://github.com/dawidolko/Website-Templates/blob/master/README.md).

## Using a template

There is nothing to install or build.

```bash
git clone https://github.com/dawidolko/Website-Templates.git
cd Website-Templates/<template-name>
open index.html        # macOS; or serve the folder with any static server
```

A template does not depend on the rest of the repository, so you can copy just its folder. The repository is large (thousands of files); downloading one folder is often easier than cloning everything.

## How the site is served

- Branch `master`, served by GitHub Pages with Jekyll (`jekyll-theme-midnight` in [`_config.yml`](https://github.com/dawidolko/Website-Templates/blob/master/_config.yml), a custom [`_layouts/default.html`](https://github.com/dawidolko/Website-Templates/tree/master/_layouts) and page metadata in [`_data/pages.json`](https://github.com/dawidolko/Website-Templates/blob/master/_data/pages.json)).
- The root page is the README; template folders are plain static files.
- [`CNAME`](https://github.com/dawidolko/Website-Templates/blob/master/CNAME) holds `templateswebsite.dawidolko.pl`. There is no GitHub Actions workflow.
- Preview images live in `assets/`; an accessibility panel is in `a11y/`.

## Licences

The repository's [LICENSE](https://github.com/dawidolko/Website-Templates/blob/master/LICENSE) is MIT. The templates themselves come from various authors, and several folders carry their own licence file (for example the `startbootstrap-*` folders include the Apache 2.0 licence, `zenlike` and `dreamy` include a Creative Commons licence, and folders such as `metropolis` and `lazydays` state they are public domain). Check a template's own licence and credit lines before you reuse it.

## Pages

- [[Support]]
