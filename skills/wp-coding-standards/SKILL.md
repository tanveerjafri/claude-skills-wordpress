---
name: wp-coding-standards
description: Write or refactor WordPress PHP, JavaScript and CSS the way WordPress core and WordPress.org reviewers expect. Use when creating a new plugin or theme feature, cleaning up legacy WordPress code, or preparing code for phpcs with the WordPress Coding Standards.
---

# WordPress coding standards

Code that WordPress developers can read and WordPress.org reviewers accept on the first try.

## Structure
- One main plugin file with the header (`Plugin Name`, `Version`, `Requires at least`, `Requires PHP`, `License`, `Text Domain`), constants for version, path and URL, then `require_once` of files in `includes/`.
- Every PHP file that is not the main file starts with `if ( ! defined( 'ABSPATH' ) ) { exit; }`.
- Prefix everything global with a short, unique prefix: functions, classes, constants, options, transients, meta keys, hooks, AJAX actions, script handles, CSS classes. Four or more characters, never `wp_` or `wc_`.
- Keep logic out of templates. Admin code loads only in admin (`is_admin()` for loading, never for permission).

## PHP style (WordPress Coding Standards)
- Tabs for indentation, spaces inside parentheses: `if ( $a ) {`, `foo( $bar );`, `array( 'a' => 1 )`.
- Yoda conditions for comparisons with literals: `if ( 'yes' === $value )`.
- Strict comparisons (`===`, `in_array( $x, $list, true )`).
- `snake_case` for functions and variables, `Upper_Snake_Case` for classes, `UPPER_CASE` for constants.
- Braces on every control structure, even one line.
- DocBlocks on functions with `@param` and `@return`.
- Target the plugin's `Requires PHP`; do not use newer syntax than it allows.

## Data in, data out
- Read request values with `wp_unslash()` then sanitize: `sanitize_text_field()`, `sanitize_textarea_field()`, `sanitize_email()`, `sanitize_key()`, `absint()`, `esc_url_raw()`, `wp_kses_post()`.
- Escape at output with the function for the context (`esc_html`, `esc_attr`, `esc_url`, `esc_textarea`, `wp_kses_post`). Escape translated strings too: `esc_html__()`, `esc_attr_e()`.
- Database: use the WordPress APIs first (options, post meta, `WP_Query`, `get_posts`). For custom tables, `$wpdb->prepare()` every query and create tables with `dbDelta()`.
- Settings: Settings API (`register_setting` with a `sanitize_callback`) or `admin_post_` handlers with a nonce and a capability check.

## Internationalization
- Every user-facing string goes through `__()`, `_e()`, `esc_html__()`, `_n()` or `_x()` with the plugin's text domain as a **literal string**, never a variable or constant.
- Use placeholders with `sprintf()` and a `/* translators: */` comment, never string concatenation of translated pieces.
- The text domain matches the plugin folder slug.

## Assets
- Register and enqueue with `wp_enqueue_script()` / `wp_enqueue_style()`, only on the screens that need them (check the `$hook` in `admin_enqueue_scripts`).
- Pass data with `wp_localize_script()` or `wp_add_inline_script()`, never by echoing `<script>` tags with PHP values.
- Use `array( 'strategy' => 'defer' )` (WordPress 6.3+) for front-end scripts that don't need to block rendering.
- Version assets with the plugin version so caches refresh.

## Hooks
- Name custom hooks with the prefix and document their arguments.
- Use priorities on purpose; note in a comment why when it isn't 10.
- Remove only what you added; don't unhook core behavior globally to fix one screen.

## Lint
Run the official standard where possible:

```
composer require --dev wp-coding-standards/wpcs dealerdirect/phpcodesniffer-composer-installer
vendor/bin/phpcs --standard=WordPress --extensions=php .
```

Fix real issues; for a justified exception, add a targeted `// phpcs:ignore Rule.Name -- reason.` rather than disabling a whole sniff.
