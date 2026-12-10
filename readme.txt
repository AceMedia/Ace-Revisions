=== Ace Revisions ===
Contributors: shanerounce
Tags: revisions, post meta, taxonomy, history, audit
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 0.4.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Revision history for post meta and taxonomy terms. Tracks who changed what, when and from where, with restore.

== Description ==

Revision history for post meta and taxonomy terms. Tracks who changed what, when and from where, with restore.

Part of the Ace plugin family (Ace Crawl Enhancer, Ace Redis Cache, Ace Community Events). Generic by design: anything site-specific stays behind settings or hooks so the same plugin can be dropped into any site.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/`, or install the zip from Plugins > Add New.
2. Activate it through the Plugins screen.
3. Configure it from the plugin's settings screen where one exists.

== Frequently Asked Questions ==

= Where do I report a bug or ask for a feature? =

Open an issue on the plugin's GitHub repository.

== Changelog ==

= 0.4.2 =
* Plugin Check clean-up: escaped settings field ids and translator comments. Tested up to WordPress 7.2.

= 0.4.1 =
* Per-type revision switches are now "switch revisions off" (off by default), so a script or a partial save can never turn revisions off by accident. Anyone who used 0.4.0's tick-to-keep setting: nothing to do, revisions are on unless you tick off.
= 0.4.0 =
* Overview now opens with what is being tracked, and the nightly clean-up (switch it on under Storage) reports its last run there.
* One-click presets under Meta keys: Ace Crawl Enhancer, WooCommerce prices and stock, featured image, redirect meta.
* Meta saved after the revision is written (classic meta boxes, REST) is now caught, so the revision always holds the final values.
* WP-CLI: `post <id>` lists a post's revisions with the meta that changed; `batch <id> --undo` rolls back everything a batch touched; `cleanup` runs the stale-revision clean-up.
= 0.3.0 =
* Term history now uses the standard WordPress revisions: one revision per save of the whole term, with the usual compare slider and Restore. The custom history table is gone.
* New Overview tab: how many revisions the database holds and how much space they take, per content type, plus a clean-up for revisions of content nobody has touched for a chosen number of months.
* New Native limits tab: switch revisions on or off per post type, set how many to keep, and set the autosave interval, all in one place.
* Housekeeping term meta keys (timestamps, migration markers) can be ignored so they do not create noise.
* Empty values no longer count as changes.
* A settings save now takes effect immediately in the same request.
= 0.2.0 =
* Settings page rebuilt on the shared Ace layout with a guide panel on every tab, WordPress help tabs and a full Guide tab.
* Help tab on tracked term edit screens.
* Fixed first term meta writes being logged twice and batch ids set mid-request being ignored.
= 0.1.0 =
* First cut: post meta on native revisions, term change log, History with Restore on the term edit screen, WP-CLI commands.
