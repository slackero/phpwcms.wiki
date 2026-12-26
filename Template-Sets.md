# Template sets

A **template set** packages everything one CSS framework needs to act as the default frontend markup: fallback templates, `$template_default` overrides and the framework's own CSS, JS and vendor assets. A layout template selects one set in the backend; explicit content part templates still win, so a set only controls the fallback path and the template-wide defaults.

Reference docs: [Template system](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/template-system.md), [Template editor](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/template-editor.md), [Default templates](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/default-templates.md), [Assets and libs](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/assets-and-libs.md).

## Select a set

In **Admin → Templates** (`p=11`) choose **Template set** and save the template. The slug is stored in `template_var['set']` (form field `template_set`).

- Existing template rows without a value resolve to `legacy`.
- Fresh installations seed both shipped layout templates with `bootstrap-5`.
- The selected set applies to the whole layout template, including explicit content part templates and print/PDF output.
- A template or structure-level `overwrite` file still overrides individual `$template_default` keys.

## Directory contract

Sets are self-contained directories under `template/sets/<slug>/`:

```text
template/sets/bootstrap-5/
  set.php                 # manifest: label, CSS/JS assets, default flag
  template_default.php    # optional $template_default overrides
  tmpl/                   # fallback templates (<type>.tmpl names)
  css/                    # set-local CSS
  js/                     # set-local JS
  img/                    # set-local images
  vendor/                 # bundled framework files and licenses
  module/                 # optional module template overrides
    shop/en.html
    calendar/calendar.tmpl
    glossary/default/default.tmpl
  custom/                 # optional set overlay (shipped examples/extras)
    template_default.php
    tmpl/<name>.tmpl
    cntpart/<type>/<file>.tmpl
    settings/template_default/<file>.php
    module/<module>/<file>
```

Set overlay resolution: `custom/` beats the set base for `tmpl/`, `module/` and `settings/template_default/`; set-provided selectable examples live under `custom/cntpart/`. Site `template/inc_cntpart/` and `template/inc_settings/template_default/` win over set files, so user customizations stay outside sets and survive set updates. Backend choices from sets are qualified as `<set>:<file>` so the selected set is explicit.

`tmpl/` contains the fallback names already used by renderers (`images.tmpl`, `article_summary.tmpl`, `news.tmpl`, `filelist.tmpl`, …). Selectable content part templates live in site `template/inc_cntpart/<type>/` and set `custom/cntpart/<type>/`; backend choices from sets are qualified `<set>:<file>`.

### Manifest

`set.php` returns an array and has no side effects:

```php
<?php

return [
    'label' => 'Bootstrap 5',
    'description' => 'Bootstrap 5.3 fallback templates',
    'css' => [
        'vendor/bootstrap/bootstrap.min.css',
        'vendor/bootstrap-icons/bootstrap-icons.min.css',
        'css/set.css',
    ],
    'js' => [
        'vendor/bootstrap/bootstrap.bundle.min.js',
    ],
    'default' => true,
];
```

- `label` is required; optional `labels` and `descriptions` map locales to translated selector labels and descriptions inside the set definition (backend language, base-language fallback, then `label`/`description`); `description` and `default` are optional.
- `css` and `js` list set-relative paths to existing files. External URLs, absolute paths, traversal and other extensions are rejected; invalid or missing entries are skipped and logged once per request.
- `legacy` is a physical set in `template/sets/legacy/` with the same `tmpl/` contract and no assets. `template/inc_default/` is removed; the backend dashboard template lives at `template/startup.php`.
- Sets must not reference `template/lib/` or a CDN; bundle required files under `vendor/` with their licenses.

### Fallback resolution

Each content part renderer uses this chain:

1. Site content part template (`template/inc_cntpart/<type>/<name>.tmpl`).
2. Active set custom content part template (`template/sets/<set>/custom/cntpart/<type>/<name>.tmpl`).
3. Active set fallback (`template/sets/<set>/custom/tmpl/<name>.tmpl`, then `template/sets/<set>/tmpl/<name>.tmpl`).
4. Legacy set fallback (`template/sets/legacy/custom/tmpl/<name>.tmpl`, then `template/sets/legacy/tmpl/<name>.tmpl`).
5. Hard-coded renderer fallback.

Print, PDF and newsletter wrapper templates (`print.tmpl`, `pdf.tmpl`, `subscribe.tmpl`, `unsubscribe.tmpl`) are resolved through the active set and legacy set fallback too.

Modules follow the same idea: an explicitly selected module template wins, then `template/sets/<set>/custom/module/<module>/<name>`, then `template/sets/<set>/module/<module>/<name>`, then the module's own `template/` fallback. Wired modules: Shop (`shop`), Calendar (`calendar`) and Glossary (`glossary`). Shop set overrides under `custom/module/shop/` or `module/shop/` must keep the same `CONFIG` section as the module template they replace, because the backend shop settings read `CONFIG` from the module `template/` directory.

## Config, assets and `{SET}`

`$template_default` precedence:

1. `include/config/conf.template_default.inc.php`
2. Active set's `template_default.php`, then its `custom/template_default.php` (loaded in top-level scope)
3. Layout template `overwrite`
4. Structure level `acat_overwrite`

The selected set's assets are emitted into `<head>` before template CSS, in manifest order (`css` then `js`), and stay in `<head>` even when `js_in_body` is enabled. Templates can reference set-local files with `{SET}`, which resolves to `TEMPLATE_PATH . 'sets/<slug>/'`; for `legacy` it resolves to an empty string.

## Shipped Bootstrap 5 set

`template/sets/bootstrap-5/` bundles Bootstrap 5.3 and Bootstrap Icons under `vendor/` with their licenses, supplies Bootstrap 5 `classes`, `attributes`, `search_highlight` and `settings.form_field_markup` defaults, and provides fallback templates plus baseline styling in `css/set.css` for legacy fallback classes. The set also ships `faq.tmpl`, `felogin.tmpl`, `map.tmpl` and `recipe.tmpl` fallback templates; `template/inc_cntpart/` ships no BS5-named duplicates.

Migration note: a template that still includes Bootstrap or Bootstrap Icons manually in its `htmlhead` gets duplicate assets after selecting `bootstrap-5`; remove those manual links or stay on `legacy`. Explicit legacy content part templates relying on old `$template_default` class values can also change appearance; use a template or category `overwrite` file for individual overrides.

## Upgrading

Existing template rows without `set` resolve to `legacy`; no database revision is needed for the set field. When legacy templates move from `template/inc_default/*.tmpl` to `template/sets/legacy/tmpl/`, the in-app updater and `setup/upgrade.php` preserve customized old files by copying modified files to `template/sets/legacy/custom/tmpl/<name>.tmpl`; unmodified files are removed. Existing custom target files are not overwritten; conflicting sources stay in `template/inc_default/`. `template/inc_default/startup.php` moved to `template/startup.php`; old copies are removed when the new path ships, and the old `template/inc_default/` directory is removed when empty, including a stale `.htaccess` protector. Shipped `template/inc_cntpart/**/BS5*.tmpl` opt-in templates were removed (pre-release breaking change); the `bootstrap-5` set's `tmpl/` defaults replace them, including `faq.tmpl`, `felogin.tmpl`, `map.tmpl` and `recipe.tmpl` fallbacks. The in-app updater removes old shipped copies through its file plan; `setup/upgrade.php` removes the eight obsolete shipped BS5 basenames while preserving custom `BS5-*` lookalikes. Revision `r569` clears stored `BS5*.tmpl` selections in `phpwcms_articlecontent.acontent_template` and serialized `acontent_form` template fields, and resets `phpwcms_article.article_image` `tmpllist`/`tmplfull` to `default`; its revision report counts cleared content part rows and reset article rows. Removed variants without a shipped set equivalent (`BS5-Cards.tmpl`, `BS5-Carousel.tmpl`, `BS5-Grid.tmpl`, `BS5-Inline.tmpl`, `BS5-ListGroup.tmpl`, `BS5-Tabs.tmpl`, custom CPT `BS5-*.tmpl`) are not mapped; re-select a template afterwards if the variant matters. Site customizations in `template/inc_cntpart/` and `template/inc_settings/template_default/` stay in place and win over set files. For manual upgrades, copy customized old `inc_default` templates to `template/sets/legacy/custom/tmpl/`, move custom dashboard markup to `template/startup.php`, and remove the obsolete shipped `inc_cntpart/**/BS5*.tmpl` files yourself; the first backend login or `setup/upgrade.php` run applies revision `r569`.

## Access protection

The shipped web server rules (`.htaccess`, `_.htaccess`, `nginx.conf`, `web.config`) block `template/sets/<slug>/tmpl/`, `template/sets/<slug>/module/`, `template/sets/<slug>/custom/` and PHP execution under `template/`. The `css/`, `js/`, `img/` and `vendor/` directories stay publicly readable.
