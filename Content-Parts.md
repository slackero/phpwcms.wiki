A content part ("CP") is one functional block inside an article — a text with image, an image gallery, a form, a search, a teaser list and so on. Every article is a stack of content parts; that stack is what the frontend renders into the `{CONTENT}` slot of the page layout. Editors add, order, group and hide the parts in the article detail view of the backend.

Full reference: **[Content parts documentation](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/index.md)**.

## How the stack renders

The dispatcher is `include/inc_front/content.article.inc.php`. It selects the visible, non-trashed rows of `phpwcms_articlecontent` for the current article, inside their live/kill date window and matching the visitor's login state, and orders them by `acontent_sorting` (the backend up/down arrows) and then by row ID. Each row is rendered by its own renderer; the dispatcher wraps it with the anchor (`acontent_anchor` → `<a id="cpid<N>">`), spacer classes (`acontent_before` / `acontent_after`), block assignment (`acontent_block`, default `CONTENT`), tab/accordion grouping (`acontent_tab`), pagination and the back-to-top link.

The layout template may also request content parts assigned to the `SYSTEM` block through its `[SYSTEM]` marker.

## Content part types

Types are identified by `acontent_type`, mapped to backend labels in `$wcs_content_type` (`include/inc_lib/article.contenttype.inc.php`). IDs are historical and not consecutive; unlisted IDs belong to removed types.

| ID | Backend label | Reference |
| -- | ------------- | --------- |
| 0 | Plain text | [Plain text](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/00-plaintext.md) |
| 1 | Text w/image | [Text w/image](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/01-text-with-image.md) |
| 2 | Images | [Images](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/09-images.md) |
| 3 | Link &amp; email | [Link &amp; email](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/07-link-email.md) |
| 4 | List | [List](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/05-list.md) |
| 5 | Link list | [Link list](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/08-linklist.md) |
| 6 | HTML | [HTML](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/02-html.md) |
| 7 | File list | [File list](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/16-filelist.md) |
| 8 | Teaser/link article | [Teaser/link article](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/17-teaser-link-article.md) |
| 9 | Multimedia | [Multimedia](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/12-multimedia.md) |
| 10 | Email form generator [old] | [Email form generator (old)](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/26-email-form-old.md) |
| 11 | Code | [Code](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/04-code.md) |
| 12 | Newsletter | [Newsletter](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/27-newsletter-cp.md) |
| 13 | Search | [Search](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/20-search.md) |
| 14 | WYSIWYG HTML | [WYSIWYG HTML](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/03-wysiwyg-html.md) |
| 15 | Article menu | [Article menu](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/18-article-menu.md) |
| 16 | E-card | [E-card](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/24-ecard.md) |
| 18 | Guestbook/comment | [Guestbook/comment](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/28-guestbook.md) |
| 19 | Sitemap | [Sitemap](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/21-sitemap.md) |
| 21 | Ext. content | [Ext. content](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/23-ext-content.md) |
| 22 | RSS feed | [RSS feed](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/22-rss-feed.md) |
| 23 | Form | [Form](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/25-form.md) |
| 24 | Contentpart alias | [Contentpart alias](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/29-contentpart-alias.md) |
| 25 | HTML5/Flash media player | [HTML5/Flash media player](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/13-flashplayer.md) |
| 26 | Recipe | [Recipe](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/32-recipe.md) |
| 27 | FAQ | [FAQ](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/33-faq.md) |
| 28 | Frontend login | [Frontend login](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/34-frontend-login.md) |
| 29 | Images &lt;div&gt; | [Images &lt;div&gt;](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/10-images-div.md) |
| 30 | Plug-in | module content part, see below |
| 31 | Images special | [Images special](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/11-images-special.md) |
| 32 | Tabs | [Tabs](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/35-tabs.md) |
| 33 | News | [News](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/19-news.md) |
| 50 | Rollover images | [Rollover images](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/14-rollover-images.md) |
| 51 | Map | [Map](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/15-map.md) |
| 52 | PHP variables | [PHP variables](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/30-php-variables.md) |
| 60 | Custom CP | [Custom CP](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/36-custom-cp.md) |
| 89 | Poll | [Poll](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/31-poll.md) |
| 100 | List | [ul-list](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/06-list-ul.md) |

Notes:

- ID 30 is reserved for modules and never listed in `$wcs_content_type` unless at least one active module registers a content part.
- Labels 4 and 100 are both "List": ID 4 converts lines to a simple `<ul>` (template driven), ID 100 builds nested `<ul>`/`<ol>`/`<dl>` markup from `~` indent markers.
- The table is ordered by ID. The backend select lists the types alphabetically by label by default (`$phpwcms['cnt_sort'] = 'a-z'`); `z-a` reverses it, empty keeps the definition order.

## Module content parts (type 30)

A module provides its own content part by setting `$_module_contentpart = true` in its `module.default.php`. Registration happens in `include/inc_lib/modules.check.inc.php`. A row of type 30 stores the module name in `acontent_module` and renders through the module instead of a standard renderer:

- Frontend render: `<module dir>/inc/cnt.article.php`
- Backend dialog: `<module dir>/inc/cnt.form.php`
- Submitted values: `<module dir>/inc/cnt.post.php`

The row renders only while its module stays enabled. Module-provided types are documented with their module — see the [modules reference](https://github.com/slackero/phpwcms/blob/v2-dev/docs/modules/index.md).

## File layout

Every standard content part type consists of a small set of files numbered by its ID:

| File | Role |
| ---- | ---- |
| `include/inc_lib/content/cnt<N>.readform.inc.php` | Reads submitted dialog fields from `$_POST` into `$content`. |
| `include/inc_lib/content/cnt<N>.sql.inc.php` | Builds the `UPDATE phpwcms_articlecontent …` assignments. |
| `include/inc_lib/content/cnt<N>.takeval.inc.php` | Repopulates `$content` from the DB row when the dialog opens for editing. |
| `include/inc_tmpl/content/cnt<N>.inc.php` | Type-specific section of the backend dialog. |
| `include/inc_tmpl/content/cnt<N>.list.inc.php` | One-line summary shown in the article's content part list. |
| `include/inc_front/content/cnt<N>.article.inc.php` | The frontend renderer. |

A type without one of these files falls back to the `cnt0.*` variants.

Where a content part supports templates, the renderer resolves them in this order: the template selected in the dialog from `template/inc_cntpart/<type>/<name>.tmpl` or the active set's `custom/cntpart/<type>/`, then the active set fallback from `template/sets/<set>/custom/tmpl/<name>.tmpl`, then `template/sets/<set>/tmpl/<name>.tmpl`, then the legacy set fallback from `template/sets/legacy/custom/tmpl/<name>.tmpl`, then `template/sets/legacy/tmpl/<name>.tmpl`, then a built-in skeleton in the renderer.

## Related documentation

- [Content parts reference](https://github.com/slackero/phpwcms/blob/v2-dev/docs/content-parts/index.md) — every type with backend form, rendering and storage
- [Articles](https://github.com/slackero/phpwcms/blob/v2-dev/docs/backend/03-articles.md) — adding and ordering content parts in the backend
- [Concepts](https://github.com/slackero/phpwcms/blob/v2-dev/docs/general/concepts.md) — how articles, structure levels and content parts fit together
- [Modules reference](https://github.com/slackero/phpwcms/blob/v2-dev/docs/modules/index.md) — shipped modules and their content parts
