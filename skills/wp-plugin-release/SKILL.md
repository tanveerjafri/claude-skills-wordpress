---
name: wp-plugin-release
description: Prepare a WordPress plugin release - version bump, readme.txt, changelog, Plugin Check, a clean zip, WordPress.org submission and SVN tagging. Use when shipping a new plugin version, submitting a plugin to the WordPress.org directory, or fixing a review rejection.
---

# WordPress plugin release

## 1. Version bump (all three places)
- `Version:` in the main plugin file header.
- The version constant, if the plugin has one (used for asset cache busting).
- `Stable tag:` in `readme.txt`.

Search the code for the old version string to catch any others.

## 2. readme.txt
```
=== Plugin Name ===
Contributors: wporgusername
Tags: up to five, tags
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.2.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

One sentence, 150 characters or fewer, no markup.

== Description ==
== Installation ==
== Frequently Asked Questions ==
== Screenshots ==
== Changelog ==
= 1.2.0 =
* New: ...
* Fix: ...
== Upgrade Notice ==
```
- `Tested up to` is the major WordPress version you actually tested (for example 7.2).
- If the plugin contacts any external service, the Description must say which service, what is sent and when, with links to its terms and privacy policy.
- Validate with the readme validator on WordPress.org.

## 3. Checks before packaging
- Run the **Plugin Check** plugin (WordPress.org's official tool) on a test site and fix every error.
- `WP_DEBUG` on: no notices, warnings or deprecations on activation, settings pages and the front end.
- Test on the oldest WordPress and PHP versions you claim, and on the newest.
- Text domain equals the plugin slug, and every string uses it as a literal.
- No minified or obfuscated code without its source included, no bundled copies of libraries WordPress already ships (jQuery, PHPMailer), no "powered by" links on the front end without opt-in, no tracking without opt-in, nothing that phones home on activation.
- All code and bundled libraries are GPL-compatible.

## 4. Build the zip
Ship only what the plugin needs at run time. Exclude `.git`, `.github`, `node_modules`, `tests`, `phpunit.xml`, `composer.json`/`lock` (unless needed), `package.json`, source maps and build configs. The zip contains one folder named after the slug.

```
git archive --format=zip --prefix=my-plugin/ -o my-plugin-1.2.0.zip HEAD
```
Use `.gitattributes` with `export-ignore` to keep dev files out.

## 5. WordPress.org
- **First submission**: upload the zip at wordpress.org/plugins/developers/add/. The slug comes from the plugin name and can't change later. Answer the review email from the same account; fix every point they list in one new upload.
- **Releases** go through SVN:
  ```
  svn co https://plugins.svn.wordpress.org/my-plugin
  # copy the build into trunk/
  svn cp trunk tags/1.2.0
  svn ci -m "Release 1.2.0"
  ```
- **Assets** (banners, icons, screenshots) go in the top-level `assets/` folder, not in trunk: `banner-772x250.png`, `banner-1544x500.png`, `icon-128x128.png`, `icon-256x256.png`, `screenshot-1.png` matching the Screenshots captions.
- Users get the version in `Stable tag`, read from `trunk/readme.txt`. Update it last, after the tag exists.

## 6. After release
- Install the update from WordPress.org on a real site and check the changelog shows.
- Tag the same version in Git and attach the zip to a GitHub release.
