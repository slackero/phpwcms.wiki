# Security

## Reporting a vulnerability

Please report security vulnerabilities privately — do **not** open a
public issue. See the [security policy](https://github.com/slackero/phpwcms/blob/master/SECURITY.md)
for how to report.

All published advisories:
<https://github.com/slackero/phpwcms/security/advisories>

## 2026-12-18 — Security and maintenance release: 1.9.59, 1.12.13 and 2.0.0-beta.11

Dependency security release for all three lines. Affected: 1.9.58 and earlier, 1.12.12 and earlier and 2.0.0-beta.10 and earlier. Update to **1.9.59**, **1.12.13** or **2.0.0-beta.11**.

| Advisory | Issue | Severity / affected |
|---|---|---|
| [GHSA-8cx9-2gr4-3qcj](https://github.com/advisories/GHSA-8cx9-2gr4-3qcj) / PKSA-5ggd-r87z-3hk2 | `netcarver/textile` quadratic backtracking in note reference link tag handling | medium; affected ≤4.1.16, fixed in 4.1.19 (shipped from 4.1.13) |
| [GHSA-jxpx-53gf-mvvw](https://github.com/advisories/GHSA-jxpx-53gf-mvvw) | `guzzlehttp/guzzle` CLI proxy header handling | high; affected >=7.0.0,<7.19.1 and >=8.0.0,<8.8.1; fixed in 7.19.1 / 8.8.1, shipped as 8.8.1 from 7.17.4 with PSR-7 3.7.0 (1.12 and 2.0 lines) |
| [GHSA-9fwh-fc64-58p8](https://github.com/advisories/GHSA-9fwh-fc64-58p8) / CVE-2026-111234 | SimplePie non-http(s) feed URLs could expose files readable by the web server | high; affected through 1.9.0; local vendor backport in SimplePie 1.9.0; no upstream fixed release yet |
| [GHSA-24jr-wwcr-xcgm](https://github.com/advisories/GHSA-24jr-wwcr-xcgm) / CVE-2026-142188 | HTMLPurifier `URI.HostBlacklist` host matching is case-sensitive | medium; affected through 4.19.1; local vendor backport in HTMLPurifier 4.19.1; no upstream fixed release yet |

The SimplePie and HTMLPurifier backports are covered by `tests/core/test-vendor-security-patches.php` and must be re-applied after `composer update` or a vendor-replacing `composer install`. The 1.9 legacy line has no Guzzle dependency. No database revision is added; full and incremental archives are attached to each release. See the [release notes](https://github.com/slackero/phpwcms/releases) for the complete change list.

## 2026-12-07 — Security release: 1.9.57, 1.12.11 and 2.0.0-beta.9

Security release for archive file binding and private image disclosure, with follow-up fixes to three published advisories:

Affected: 1.9.49 – 1.9.56, 1.12.8 – 1.12.10 and 2.0.0-beta.1 – 2.0.0-beta.8. Update to **1.9.57**, **1.12.11** or **2.0.0-beta.9**.

| Advisory | Issue | Severity |
|---|---|---|
| [GHSA-h3r6-wcj9-5rx6](https://github.com/slackero/phpwcms/security/advisories/GHSA-h3r6-wcj9-5rx6) | Low-privilege article image binding exposes private archive files | high |
| [GHSA-9wxr-jcrj-j6vc](https://github.com/slackero/phpwcms/security/advisories/GHSA-9wxr-jcrj-j6vc) | `img/cmsimage.php`: missing frontend grant check exposes restricted images (published fix was incomplete) | high |
| [GHSA-6rq2-q6p6-m79v](https://github.com/slackero/phpwcms/security/advisories/GHSA-6rq2-q6p6-m79v) | Stored XSS through unsanitized RSS feed imports (published fix was incomplete) | high |
| [GHSA-x5fx-f274-39p8](https://github.com/slackero/phpwcms/security/advisories/GHSA-x5fx-f274-39p8) | Unauthenticated Host Header Injection poisons password reminder emails (hardening follow-up) | medium |

The article editor accepted a foreign numeric file id for the summary and list image and persisted its hash without checking file visibility; the anonymous renderer then copied the private archive original into the public image cache. Every article, content-part, custom-field, news and shop file binding now uses `phpwcms_file_binding_sql()`, and `get_cached_image()` fails closed unless an active, public, non-restricted record exists. `img/cmsimage.php` now resolves the file record for every 32-character hash, including pre-existing cache names, and sends `Content-Security-Policy: default-src 'none'; sandbox` plus `nosniff` with SVG.

Feed import escapes permalinks and source-link labels and fetches through the shared SSRF guard with per-feed CSPRNG trigger secrets. Form-mailer and system-mail paths reject CR/LF in header values, allowlist the charset and deliver only to the server-configured recipient. No database revision is added; full and incremental archives are attached to each release.

## 2026-11-26 — Security release: 1.9.56, 1.12.10 and 2.0.0-beta.8

Five advisories published on 2026-11-26, all fixed in these releases:

Affected: 1.9.50 – 1.9.55, 1.12.8 – 1.12.9 and 2.0.0-beta.7 and earlier. The chat finding does not exist on the 2.x line (no chat module). Update to **1.9.56**, **1.12.10** or **2.0.0-beta.8**.

| Advisory | Issue | Severity |
|---|---|---|
| [GHSA-2gqr-8gmv-2vg4](https://github.com/slackero/phpwcms/security/advisories/GHSA-2gqr-8gmv-2vg4) | Article and content-part titles run script in the administrator's backend origin | high |
| [GHSA-75qh-mj95-rhq3](https://github.com/slackero/phpwcms/security/advisories/GHSA-75qh-mj95-rhq3) | Profile update SQL injection enables administrator account takeover | high |
| [GHSA-4f4g-cxrq-vff5](https://github.com/slackero/phpwcms/security/advisories/GHSA-4f4g-cxrq-vff5) | Article-body download template traversal discloses local files | high |
| [GHSA-6rq2-q6p6-m79v](https://github.com/slackero/phpwcms/security/advisories/GHSA-6rq2-q6p6-m79v) | Stored cross-site scripting through unsanitized RSS feed imports | high |
| [GHSA-gv2c-9fm8-4v2q](https://github.com/slackero/phpwcms/security/advisories/GHSA-gv2c-9fm8-4v2q) | Stored XSS via user-editable backend username in the global chat | high |

The article-list finding was escaped with HTML entities only, which the browser decodes before an inline handler runs. Inline handler values and `<script>` blocks now use `js_string()`, `js_inline_string()` and `js_tooltip_string()`, which escape at JavaScript level first; `js_singlequote()` is deprecated. The other four fixes identify the profile row by session id, resolve stored download templates through the template path guard, and run imported summaries and chat names through HTMLPurifier or `html()`.

Each release attaches an incremental archive, but the fix is already contained in the full package. See the [release notes](https://github.com/slackero/phpwcms/releases) for the per-release summary.

## 2026-11-25 — Security release: 1.12.9, 1.9.55 and 2.0.0-beta.6

Ten advisories published on 2026-11-25, all fixed in these releases:

Affected: 1.9.49 – 1.12.8 and 2.0.0-beta.1 – 2.0.0-beta.5. The fixes are also part of 2.0.0-beta.7.

| Advisory | Issue | Severity |
|---|---|---|
| [GHSA-cx22-h9mj-x432](https://github.com/slackero/phpwcms/security/advisories/GHSA-cx22-h9mj-x432) | img/random_image.php: unrestricted access to caller-selected archive images | high |
| [GHSA-vf78-4qc9-mgj8](https://github.com/slackero/phpwcms/security/advisories/GHSA-vf78-4qc9-mgj8) | img/random_image.php: path traversal reads images outside the application root | high |
| [GHSA-9wxr-jcrj-j6vc](https://github.com/slackero/phpwcms/security/advisories/GHSA-9wxr-jcrj-j6vc) | img/cmsimage.php: missing frontend grant check exposes restricted images | high |
| [GHSA-j52f-5994-j8mx](https://github.com/slackero/phpwcms/security/advisories/GHSA-j52f-5994-j8mx) | Glossary template traversal permits local-file disclosure | high |
| [GHSA-f5cw-xh8w-pvjj](https://github.com/slackero/phpwcms/security/advisories/GHSA-f5cw-xh8w-pvjj) | Timestamp-seeded Content Part 28 password reset enables account takeover | high |
| [GHSA-vv25-3jh4-fw2p](https://github.com/slackero/phpwcms/security/advisories/GHSA-vv25-3jh4-fw2p) | Private file listing XSS via copyright metadata | high |
| [GHSA-555f-prgg-6g47](https://github.com/slackero/phpwcms/security/advisories/GHSA-555f-prgg-6g47) | Backend article status toggle permits cross-owner publication | high |
| [GHSA-p953-wpxf-h7c6](https://github.com/slackero/phpwcms/security/advisories/GHSA-p953-wpxf-h7c6) | Missing per-form authorization in the backend form-results export | high |
| [GHSA-28j7-mvfw-35pw](https://github.com/slackero/phpwcms/security/advisories/GHSA-28j7-mvfw-35pw) | Authenticated local file disclosure through Content Part 21 | high |
| [GHSA-f3vf-5639-qg4p](https://github.com/slackero/phpwcms/security/advisories/GHSA-f3vf-5639-qg4p) | Anonymous form upload stores scriptable HTML on the application origin | critical |

Update to **1.9.55**, **1.12.9** or **2.0.0-beta.6** (or newer). See the [release notes](https://github.com/slackero/phpwcms/releases) for the per-release summary.

## CVE-2026-110025 — Unauthenticated .phtml upload leads to remote code execution (Critical)

Published 2026-10-13 — GHSA-2c7r-324f-fxm4, CWE-434.
Reported by Fernando Viana (capivara-research).

The public Form content part (content type 23) accepted uploaded files
whose extension was not on the denylist. The default denylist did not
cover `.phtml` and other server-dependent executable extensions, so an
uploaded file was stored under the web-accessible `content/form/`
directory with its dangerous extension preserved. On web servers that
map such extensions to the PHP handler (standard Apache/mod_php
configuration), requesting the uploaded file executed it as PHP code —
without any phpwcms account or backend access.

| Line | Affected | Fixed in |
|---|---|---|
| 1.9.x legacy | 1.9.0 – 1.9.49 | **1.9.50** |
| 1.10.x – 1.12.x | 1.10.0 – 1.12.3 | **1.12.4** |
| 2.x development | up to pre-beta.1 state | **2.0.0-beta.1** |

Preconditions: a published form with an upload field, no explicit
`accept` list for that field, default upload folder `content/form/`,
and a web server that maps an executable extension to a PHP handler.

**Update immediately** if any publicly reachable form contains an
upload field: <https://github.com/slackero/phpwcms/releases>

If an immediate update is not possible, workarounds and full technical
details:
<https://github.com/slackero/phpwcms/security/advisories/GHSA-2c7r-324f-fxm4>
