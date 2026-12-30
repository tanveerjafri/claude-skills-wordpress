---
name: wp-plugin-security-review
description: Review a WordPress plugin or theme for security problems before release or after a report. Use when asked to audit, security-review or harden WordPress PHP, AJAX handlers, REST routes, admin forms, shortcodes or file uploads, or to check code before submitting it to WordPress.org.
---

# WordPress plugin security review

Find real, exploitable problems first, then hardening. Report each finding with the file and line, who can trigger it, what they gain, and the exact fix.

## How to work

1. Map the entry points before reading anything else. Search for:
   - `add_action( 'wp_ajax_` and `add_action( 'wp_ajax_nopriv_`
   - `register_rest_route(`
   - `add_action( 'admin_post_` and `admin_post_nopriv_`
   - `add_shortcode(`, `register_block_type(` with a `render_callback`
   - `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE`, `$_SERVER`, `$_FILES`, `php://input`
   - `init`, `template_redirect` or `parse_request` hooks that read the request
2. For each entry point, answer three questions in order:
   - **Who can reach it?** Logged out (`nopriv`, REST with `__return_true`, shortcodes, front-end hooks), any logged-in user (subscriber), or a specific role.
   - **Is it the same person who meant to send it?** A nonce check stops cross-site request forgery.
   - **Are they allowed to do this?** A capability check, and an ownership check when the action targets one object (order, post, user, file).
3. Follow every request value to where it is used: SQL, HTML output, file paths, URLs fetched by the server, redirects, `unserialize`, `include`, shell commands, options and meta.
4. Only then read the rest of the code for hardening issues.

## Checklist

### Access control (most common real-world bugs)
- Every state-changing AJAX, admin-post and REST handler checks a capability with `current_user_can()`. `is_admin()` is **not** a permission check; it is true for every admin-ajax request.
- REST routes have a `permission_callback`. `__return_true` is only acceptable for public, read-only data.
- Actions on one object check that the user may act on that object (`current_user_can( 'edit_post', $id )`, the order belongs to the customer, the file is theirs).
- `wp_ajax_nopriv_` handlers do nothing a visitor shouldn't, and are rate-limited if they send mail or hit external APIs.

### Request forgery
- Forms use `wp_nonce_field()` and the handler calls `check_admin_referer()`; AJAX uses `check_ajax_referer()`; REST requests from the admin send the `wp_rest` nonce in `X-WP-Nonce`.
- No state changes on a plain GET link without a nonce (`wp_nonce_url()`).
- A nonce proves intent, not permission. A nonce check without a capability check is still a finding.

### Injection
- SQL: every variable goes through `$wpdb->prepare()` with `%s`, `%d`, `%f` or `%i` (identifiers, WordPress 6.2+). `esc_sql()` alone inside quotes is fragile. `LIKE` values use `$wpdb->esc_like()` first. `ORDER BY` and column names come from an allow-list.
- Output: escape late, at the point of output, for the right context: `esc_html()`, `esc_attr()`, `esc_url()`, `esc_js()`, `esc_textarea()`, `wp_kses_post()` for trusted rich HTML, `wp_kses()` with an allow-list otherwise. `wp_json_encode()` for data placed in `<script>`.
- JavaScript: no `innerHTML`, `insertAdjacentHTML` or jQuery `.html()` with values from the server or the URL; use `textContent` or build elements.
- No `eval()`, `assert()` with strings, `create_function()`, `preg_replace` with `/e`, `extract()` on request data, or `call_user_func()` with a user-chosen function name.
- Never `unserialize()` request data or data an attacker can store; use JSON. `maybe_unserialize()` on user-controlled meta is the same risk.

### Files and URLs
- Uploads go through `wp_handle_upload()` or `media_handle_upload()` with an allow-list of MIME types checked by `wp_check_filetype_and_ext()`. Never trust `$_FILES[...]['type']` or the extension alone. Never allow `.php`, `.phtml`, `.phar` or `.svg` without sanitizing.
- File paths built from input are checked with `validate_file()` and confirmed with `realpath()` to sit inside the expected folder.
- Server-side fetches of a user-supplied URL use `wp_safe_remote_get()` / `wp_safe_remote_post()` (blocks internal addresses).
- Redirects to a user-supplied URL use `wp_safe_redirect()` followed by `exit`.

### Data exposure
- Secrets (API keys, tokens) are not printed back into pages, localized scripts or REST responses. Prefer a constant in `wp-config.php` over an option.
- REST and AJAX responses return only the fields the caller needs; no full user objects, emails or order data to other users.
- Debug output, `var_dump`, `error_log` of personal data, and stack traces are removed.
- Every PHP file that can be loaded directly starts with `if ( ! defined( 'ABSPATH' ) ) { exit; }`.

## Severity

| Level | Meaning |
|---|---|
| Critical | Logged-out visitor can run code, read or change the database, or take over an account |
| High | Subscriber-level user can do the same, or a logged-out visitor can change settings or data |
| Medium | Needs a higher role, user interaction (CSRF), or leaks limited data |
| Low | Hardening, defence in depth, unlikely conditions |

## Report format

```
## [Severity] Short title
File: path/to/file.php:123
Reachable by: logged-out visitors via admin-ajax.php?action=xyz
What happens: ...
Fix: (code)
```

End with a short list of what you checked and found clean, so the reader knows the coverage. Do not report theoretical issues as findings without a path from an entry point; list them under hardening.
