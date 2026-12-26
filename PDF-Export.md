# Optional PDF export (mPDF)

phpwcms 2.x renders a page as PDF when it is requested with `?print=2` or through the `[PRINT_PDF]…[/PRINT_PDF]` tag. PDF output uses the optional [mPDF](https://mpdf.github.io/) library and is disabled by default.

mPDF is not bundled in the core archive (about 93 MB uncompressed, mostly fonts). Install it through the setup wizard or manually, then enable it in the configuration.

## Install

### Setup wizard (recommended)

On step 5 (*Content & media defaults*) check **Install mPDF addon and enable frontend PDF export**. Setup downloads `phpwcms-mpdf-addon.zip` for the matching release from GitHub, extracts it into `include/vendor-mpdf/`, and writes `$phpwcms['enable_pdf'] = 1`.

- Needs the PHP `zip` extension, HTTPS access to `github.com` / `release-assets.githubusercontent.com`, and a writable `include/` directory.
- A failed download or extraction is non-fatal: setup finishes with `enable_pdf = 0` and shows a warning on step 6 with the manual install path.

### Manual addon

Download `phpwcms-mpdf-addon.zip` from the matching [GitHub release](https://github.com/slackero/phpwcms/releases), extract it into the phpwcms root (it creates `include/vendor-mpdf/`), then set:

```php
$phpwcms['enable_pdf'] = 1;
```

### Composer

```bash
composer require mpdf/mpdf
```

Then set `$phpwcms['enable_pdf'] = 1;` in `include/config/conf.inc.php`.

## Configuration

| Key / section | Meaning |
| ------------- | ------- |
| `$phpwcms['enable_pdf']` | `1` enables frontend PDF export, `0` disables it. |
| `$phpwcms['wkhtmltopdf_path']` | Deprecated in v2. If set and executable it is tried first; if it fails, phpwcms falls back to mPDF when `enable_pdf = 1`. Leave empty. |
| `[PDF_SETTINGS]…[/PDF_SETTINGS]` in `template/sets/legacy/tmpl/pdf.tmpl` | INI options: `PDF_file_prefix`, `PDF_font_size`, `PDF_page_format` (default `A4`), `PDF_orientation` (`P` or `L`). |

mPDF uses `<storage_path>/tmp/mpdf` (mode `0700`) as its private temp directory and streams the PDF from memory with `Content-Disposition: inline`; no PDF file is served from a public URL. Remote assets referenced by the page are fetched through an SSRF-guarded client (same-origin, public IP pinning, no redirects).

The addon directory `include/vendor-mpdf/` is excluded from the in-app updater and the standalone upgrade script, and blocked from public access by the shipped server rules (`.htaccess`, `_.htaccess`, `nginx.conf`, `web.config`).

## Requirements

- PHP 8.5, `zip` extension, and a graphics library (GD or ImageMagick/Imagick) as in [System requirements](https://github.com/slackero/phpwcms/blob/v2-dev/docs/requirements/index.md).
- `ext-curl` in the PHP build (mPDF asset fetches use the custom client).

## Reference

- [Frontend page rendering](https://github.com/slackero/phpwcms/blob/v2-dev/docs/frontend/page-rendering.md)
- [Setup wizard](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/setup-wizard.md)
- [Configuration file](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/config-file.md)
- [Default templates](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/default-templates.md)
