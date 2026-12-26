Welcome to the **phpwcms** wiki!

phpwcms is a fast, flexible and developer-friendly open source CMS and CMS framework running on PHP and MySQL/MariaDB. These pages collect HowTos that go beyond the manual — the current reference documentation ships inside the repository under [`docs/`](https://github.com/slackero/phpwcms/tree/v2-dev/docs).

### Quick links

* **Website** — [phpwcms.org](https://www.phpwcms.org)
* **Support forum** — [forum.phpwcms.org](https://forum.phpwcms.org)
* **Releases** — [github.com/slackero/phpwcms/releases](https://github.com/slackero/phpwcms/releases)
* **Changelog** — [`CHANGELOG.md`](https://github.com/slackero/phpwcms/blob/master/CHANGELOG.md)
* **Security policy** — [`SECURITY.md`](https://github.com/slackero/phpwcms/blob/master/SECURITY.md)
* **PHP requirements** — [`docs/requirements`](https://github.com/slackero/phpwcms/blob/v2-dev/docs/requirements/index.md)
* **Installing and updating** — [`docs/installation`](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/updating.md)
* **Optional PDF export** — [[PDF export]] (mPDF addon, `?print=2`) and [`docs/frontend/page-rendering.md`](https://github.com/slackero/phpwcms/blob/v2-dev/docs/frontend/page-rendering.md)
* **Template sets** — [[Template sets]] (self-contained fallback templates and framework assets per layout template) and [`docs/templates/template-system.md`](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/template-system.md)

### Documentation (phpwcms 2.x)

The complete reference manual ships with the source in [`docs/`](https://github.com/slackero/phpwcms/tree/v2-dev/docs). It covers the current branch only. Start at [`docs/index.md`](https://github.com/slackero/phpwcms/blob/v2-dev/docs/index.md), or browse the section indexes below — every single page is listed in [`docs/llms.txt`](https://github.com/slackero/phpwcms/blob/v2-dev/docs/llms.txt).

* **General** — [core concepts](https://github.com/slackero/phpwcms/blob/v2-dev/docs/general/concepts.md), [URL handling](https://github.com/slackero/phpwcms/blob/v2-dev/docs/general/url-handling.md)
* **Requirements** — [system requirements](https://github.com/slackero/phpwcms/blob/v2-dev/docs/requirements/index.md): server, PHP, database and extensions
* **Installation and updates** — [fresh installation](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/fresh-install.md), [setup wizard](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/setup-wizard.md), [Docker](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/docker.md), [updating](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/updating.md), [configuration file](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/config-file.md)
* **Administration** — [admin panel](https://github.com/slackero/phpwcms/blob/v2-dev/docs/administration/admin-panel.md), [users and usergroups](https://github.com/slackero/phpwcms/blob/v2-dev/docs/administration/users-usergroups.md), [file storage](https://github.com/slackero/phpwcms/blob/v2-dev/docs/administration/file-storage.md), [SEO settings](https://github.com/slackero/phpwcms/blob/v2-dev/docs/administration/seo-settings.md), [cache and performance](https://github.com/slackero/phpwcms/blob/v2-dev/docs/administration/cache-performance.md), [image processing](https://github.com/slackero/phpwcms/blob/v2-dev/docs/administration/image-processing.md), [whitelabel branding](https://github.com/slackero/phpwcms/blob/v2-dev/docs/administration/whitelabel.md)
* **Backend** — [overview](https://github.com/slackero/phpwcms/blob/v2-dev/docs/backend/01-overview.md), [structure tree](https://github.com/slackero/phpwcms/blob/v2-dev/docs/backend/02-structure-tree.md), [articles](https://github.com/slackero/phpwcms/blob/v2-dev/docs/backend/03-articles.md), [files and file center](https://github.com/slackero/phpwcms/blob/v2-dev/docs/backend/04-files-filecenter.md), [messaging](https://github.com/slackero/phpwcms/blob/v2-dev/docs/backend/05-messaging.md), [profile](https://github.com/slackero/phpwcms/blob/v2-dev/docs/backend/06-profile.md)
* **Frontend** — [page rendering](https://github.com/slackero/phpwcms/blob/v2-dev/docs/frontend/page-rendering.md), [frontend scripts](https://github.com/slackero/phpwcms/blob/v2-dev/docs/frontend/frontend-scripts.md), [deprecated tags](https://github.com/slackero/phpwcms/blob/v2-dev/docs/frontend/deprecated-tags.md), [RSS feeds](https://github.com/slackero/phpwcms/blob/v2-dev/docs/frontend/rss-feeds.md), and the [replacement tag reference](https://github.com/slackero/phpwcms/blob/v2-dev/docs/frontend/replacement-tags/index.md) (`NAV_LIST_UL`, `SHOW_CONTENT`, meta, date/time, login, RSS, functions)
* **Templates** — [template system](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/template-system.md), [layout tags](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/layout-tags.md), [template editor](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/template-editor.md), [default templates](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/default-templates.md), [assets and libs](https://github.com/slackero/phpwcms/blob/v2-dev/docs/templates/assets-and-libs.md)
* **Content parts** — [all 37 content part types](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/index.md)
* **Modules** — [all shipped modules](https://github.com/slackero/phpwcms/blob/v2-dev/docs/modules/index.md): shop, calendar, newsletter, ads, feed import, addresses, SEO log, statistics, glossary

### Older documentation (phpwcms 1.x)

These community sites predate the documentation that ships with phpwcms 2.x. They still help with legacy 1.x installations, but they do not describe current releases:

* **[docu.phpwcms.org](https://docu.phpwcms.org/)** — German language documentation site, covering phpwcms up to 1.7.x, last updated in 2015
* **[wiki.phpwcms.org](https://wiki.phpwcms.org/)** — snapshot of the former community HowTo wiki
* **[yaml.phpwcms.org](https://yaml.phpwcms.org/)** — “yamlit”, step-by-step tutorials for building phpwcms templates on the YAML CSS framework (YAML 3.1 era)

The support forum at **[forum.phpwcms.org](https://forum.phpwcms.org)** is still active and is the place to ask about any phpwcms version.

### Versions and PHP

| phpwcms | GitHub branch | PHP |
| ------- | ------------- | --- |
| 2.0.x (beta, 2.0.0-beta.12) | [`v2-dev`](https://github.com/slackero/phpwcms/tree/v2-dev) | 8.5 or newer |
| 1.12.x (stable, 1.12.13) | [`master`](https://github.com/slackero/phpwcms/tree/master), [`v1.10-dev`](https://github.com/slackero/phpwcms/tree/v1.10-dev) | 8.2 or newer |
| 1.9.x (legacy, 1.9.59) | [`v1.9-dev`](https://github.com/slackero/phpwcms/tree/v1.9-dev), [`phpwcms-legacy`](https://github.com/slackero/phpwcms/tree/phpwcms-legacy) | 7.4 or newer |

Details, including what to watch when moving an old installation to a newer PHP, are on [[Updating PHP]].

### Recent releases

* **2026-12-24 — [2.0.0-beta.12](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.12)** (prerelease): adds optional frontend PDF export via mPDF (`?print=2`, `enable_pdf = 1`, `phpwcms-mpdf-addon.zip` release asset; setup wizard step 5 can download and extract it), single-file upload replace option, `{FILE_CHANGEDATE}` file-list tag, PHPStan level 6 with baseline, updated Composer packages (CommonMark 2.11.2, Textile 4.1.20, portable-utf8 7.2.1), Docker GD AVIF and ImageMagick/Imagick AVIF/HEIC codec support, backend POST defaults, and security hardening. The attached `phpwcms-mpdf-addon.zip` installs the optional PDF backend into `include/vendor-mpdf/`; no database revision is added.
* **2026-12-18 — [1.9.59](https://github.com/slackero/phpwcms/releases/tag/v1.9.59), [1.12.13](https://github.com/slackero/phpwcms/releases/tag/v1.12.13) / [2.0.0-beta.11](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.11)** (the 2.0 release is a prerelease): security and maintenance release. Fixes `netcarver/textile` quadratic backtracking ([GHSA-8cx9-2gr4-3qcj](https://github.com/advisories/GHSA-8cx9-2gr4-3qcj) / PKSA-5ggd-r87z-3hk2, medium, ≤4.1.16) by shipping Textile 4.1.19 (from 4.1.13), the Guzzle CLI proxy header issue ([GHSA-jxpx-53gf-mvvw](https://github.com/advisories/GHSA-jxpx-53gf-mvvw), high, 1.12 and 2.0 only, Guzzle 7.17.4 → 8.8.1 / PSR-7 2.13.7 → 3.7.0), and carries vendor backports for SimplePie ([GHSA-9fwh-fc64-58p8](https://github.com/advisories/GHSA-9fwh-fc64-58p8) / CVE-2026-111234, high, through 1.9.0) and HTMLPurifier ([GHSA-24jr-wwcr-xcgm](https://github.com/advisories/GHSA-24jr-wwcr-xcgm) / CVE-2026-142188, medium, through 4.19.1). 1.12.13/2.0.0-beta.11 replace the abandoned `greew/oauth2-azure-provider` with a bundled copy of the MIT Microsoft Entra ID provider and update Composer/npm packages; 1.12.13 replaces GIF/PNG icon sets with SVG. 2.0.0-beta.11 raises the minimum PHP to **8.5** and adds jQuery 4.1 as an opt-in frontend library, configurable CP 25/60 field markup, line-break-safe editor saving, file-manager target and ownership hardening, newsletter send hardening and the PHP 8.6 PHPStan target. File manager fixes and WYSIWYG plain-textarea defaults are backported to all lines. Each release attaches a full archive and an incremental `changes-from-<previous-version>` archive. No database revision is added.
* **2026-12-08 — [1.9.58](https://github.com/slackero/phpwcms/releases/tag/v1.9.58), [1.12.12](https://github.com/slackero/phpwcms/releases/tag/v1.12.12) / [2.0.0-beta.10](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.10)** (the 2.0 release is a prerelease): maintenance release that fixes the web-server rules of the 2026-12-07 hardening, which blocked `include/inc_act/` and made browser-posted backend actions such as saving the structure return 404. `include/inc_act/`, the `cnt51` file-list popup and its map renderer, module template assets and the shop API are reachable again; the shop API exemption now requires exactly one module directory, so a nested `api.shop.php` stays blocked. The shipped `_.htaccess` also denies PHP and alternate PHP extensions in `content/`, `upload/`, `filearchive/`, `picture/` and `template/`, matching `.htaccess`. 2.0.0-beta.10 adds an administrator-only Delete button that removes all stored results of a form content part (CP 25). Each release attaches a full archive and an incremental `changes-from-<previous-version>` archive. No database revision is added.
* **2026-12-07 — [1.9.57](https://github.com/slackero/phpwcms/releases/tag/v1.9.57), [1.12.11](https://github.com/slackero/phpwcms/releases/tag/v1.12.11) / [2.0.0-beta.9](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.9)** (the 2.0 release is a prerelease): security release that publishes the archive file-binding fix ([GHSA-h3r6-wcj9-5rx6](https://github.com/slackero/phpwcms/security/advisories/GHSA-h3r6-wcj9-5rx6)) and completes the `img/cmsimage.php` and public image-cache fix ([GHSA-9wxr-jcrj-j6vc](https://github.com/slackero/phpwcms/security/advisories/GHSA-9wxr-jcrj-j6vc)), RSS feed-import escaping ([GHSA-6rq2-q6p6-m79v](https://github.com/slackero/phpwcms/security/advisories/GHSA-6rq2-q6p6-m79v)) and email header hardening ([GHSA-x5fx-f274-39p8](https://github.com/slackero/phpwcms/security/advisories/GHSA-x5fx-f274-39p8)). Also adds CSRF engine hardening, SSRF guards for remote includes and feed import, template-path confinement, export formula neutralization and case-insensitive web-server deny rules. Each release attaches a full archive and an incremental `changes-from-<previous-version>` archive. No database revision is added.
* **2026-11-26 — [1.9.56](https://github.com/slackero/phpwcms/releases/tag/v1.9.56), [1.12.10](https://github.com/slackero/phpwcms/releases/tag/v1.12.10) / [2.0.0-beta.8](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.8)** (the 2.0 release is a prerelease): five security fixes with published advisories — inline JavaScript in the article structure list (GHSA-2gqr-8gmv-2vg4), profile update SQL injection (GHSA-75qh-mj95-rhq3), article-body download template traversal (GHSA-4f4g-cxrq-vff5), stored XSS through RSS imports (GHSA-6rq2-q6p6-m79v) and stored XSS in the global chat (GHSA-gv2c-9fm8-4v2q, 1.x only). Each release also attaches an incremental `changes-from-<previous-version>` archive. No database revision is added.
* **2026-11-25 — [2.0.0-beta.7](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.7)** (prerelease): dependency release — `league/commonmark` 2.10.9 (GHSA-jj45-w5cj-2hc8) and TinyMCE 8.11.0. The security fixes of 2.0.0-beta.6 are included.
* **2026-11-25 — [2.0.0-beta.6](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.6)** (prerelease): ten security fixes (access control, path traversal, XSS, password reset), private storage moved out of the document root (`$phpwcms['storage_path']`, revision `r565`), article ownership enforcement, an installation-specific session cookie and a backend Security Check.
* **2026-11-25 — [1.12.9](https://github.com/slackero/phpwcms/releases/tag/v1.12.9) / [1.9.55](https://github.com/slackero/phpwcms/releases/tag/v1.9.55)**: the same ten security fixes backported to the stable and legacy lines; revision `r568` shrinks the alias indexes for utf8mb4 installs. Every fixed issue links to its published advisory in the release notes.
* **2026-11-18 — [2.0.0-beta.5](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.5) / [1.12.8](https://github.com/slackero/phpwcms/releases/tag/v1.12.8) / [1.9.54](https://github.com/slackero/phpwcms/releases/tag/v1.9.54)**: security release for executable form upload file names (GHSA-rjq8-9qhx-wpf6, revision `r563`).
* **2026-11-01 — [2.0.0-beta.2](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.2)** (prerelease): raises the runtime baseline to **PHP 8.4**, fixes form file size/max persistence, article content part type on form submit, file usage detection in custom fields, and the revision engine.
* **2026-11-01 — [1.12.5](https://github.com/slackero/phpwcms/releases/tag/v1.12.5)**: the revision engine runs every pending revision instead of only the newest one (an upgrade from 1.9.50 could skip r554 and hide all articles), drops the obsolete `sysvalue_tstamp` column and the `phpwcms_bad_behavior` table, plus dependency updates.
* **2026-11-01 — [1.9.51](https://github.com/slackero/phpwcms/releases/tag/v1.9.51)**: the same revision engine fix for the PHP 7.4 legacy line, plus dependency updates.
* **2026-10-03 — [1.12.4](https://github.com/slackero/phpwcms/releases/tag/v1.12.4) / [1.9.50](https://github.com/slackero/phpwcms/releases/tag/v1.9.50) / [2.0.0-beta.1](https://github.com/slackero/phpwcms/releases/tag/v2.0.0-beta.1)**: security releases fixing CVE-2026-110025 (unauthenticated `.phtml` upload leading to remote code execution) together with the 2026-09 audit findings. Run **1.9.51+, 1.12.5+ or 2.0.0-beta.2+** — every older version is affected.

Full history: [`CHANGELOG.md`](https://github.com/slackero/phpwcms/blob/master/CHANGELOG.md) and the [release notes](https://github.com/slackero/phpwcms/releases).

### Installing phpwcms

1. Place the phpwcms files in your web server's document root.
2. Installing from Git requires the Composer dependencies: `composer install` (PHP 8.4 for 2.x, PHP 8.2 for 1.12.x). Release archives already ship `include/vendor/`.
3. Open `http://your-domain.com/setup/` and follow the setup wizard to configure the database and your administrator account.
4. Remove or protect the `/setup` folder afterwards, and use the shipped server config as a starting point: `_.htaccess` (Apache), `nginx.conf` (Nginx) or `web.config` (IIS).

Full walkthrough: [`docs/installation`](https://github.com/slackero/phpwcms/tree/v2-dev/docs/installation).

### Updating an existing installation

Back up the database **and** the files (`include/config/conf.inc.php`, `template/`, `filearchive/`, `content/images/`, `<storage_path>/tmp/`) to a location off the web server before you start.

* phpwcms 2.0.0 and newer: **Admin → System Update** (`phpwcms.php?do=admin&p=18`).
* Older installations and 1.x migrations: run [`setup/upgrade.php`](https://raw.githubusercontent.com/slackero/phpwcms/v2-dev/setup/upgrade.php) from the command line or in the browser.

Both paths need PHP 8.4 or newer for 2.x, or PHP 8.2 for 1.12.x. Every release attaches a full archive plus `phpwcms-<version>-changes-from-<previous-version>.zip` with only the files that changed and `DELETE-THESE.txt`; extract the incremental archive over the installation for a manual update. The updater itself needs the full release package and its matching manifest. After the update open **Admin → Security Check** (`phpwcms.php?do=admin&p=20`) and run *Repair safe findings*: the updater skips `content/`, `upload/`, `filearchive/` and `include/config/`, so per-directory protector files are never refreshed by an update. Two more things changed with 2.0.0-beta.6: private storage (`tmp`, `cache`, `log`, `backup`, `form`) now lives below `$phpwcms['storage_path']` outside the document root, and every backend user has to log in once more because the session cookie name changed. See [[Updating PHP]] and [`docs/installation/updating.md`](https://github.com/slackero/phpwcms/blob/v2-dev/docs/installation/updating.md).

### Wiki pages

These pages apply to current phpwcms releases:

* [[Security]] — reporting a vulnerability, plus the published advisories and what each release fixes
* [[Updating PHP]] — supported PHP versions per branch, and what to watch when moving an installation to a newer PHP
* [[Reserved aliases]] — alias names phpwcms blocks, how a collision is renamed per target type, and how to extend the list
* [[Content Parts]] — content part IDs and backend labels, how the part stack renders, with a link to the reference page of every type
* [[Template sets]] — self-contained fallback templates, `$template_default` overrides and framework assets selected per layout template
* [[CKEditor Configuration]] — adjusting the legacy CKEditor 4 backend editor; phpwcms 2.x ships TinyMCE 8 as the default editor

These pages only describe phpwcms 1.x and are kept for legacy installations:

* [[Cannot redeclare boolval() with PHP5.5]] — fatal `boolval()` collision when moving an old installation to PHP 5.5
* [[WYSIWYG images empty]] — missing editor images after a PHP 5.5/5.6 upgrade
* [[Update PHP to version 5.5 or 5.6]] — former PHP upgrade page, now a pointer to [[Updating PHP]]
