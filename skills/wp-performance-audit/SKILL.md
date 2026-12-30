---
name: wp-performance-audit
description: Find and fix what makes a WordPress or WooCommerce site slow - slow database queries, bloated autoloaded options, heavy plugins, render-blocking assets, LCP and CLS problems, cron and admin-ajax load. Use when a site is slow, Core Web Vitals fail, the admin is sluggish, or before and after optimizing a site.
---

# WordPress performance audit

Measure first, fix the biggest cause, measure again. Report numbers before and after.

## 1. Measure
- Front end: PageSpeed Insights (field data first, lab second) for the homepage, a key landing page, a product or post, and the cart or contact page. Record LCP, INP, CLS and TTFB.
- Server time: TTFB with cache bypassed (`?nocache=` plus a logged-in request) shows PHP and database cost.
- Inside WordPress: Query Monitor on the slow page - total queries, slow and duplicate queries, which plugin owns them, HTTP API calls made during the page load.

## 2. Server side (TTFB)
- **Autoloaded options**: every page loads them. Check the total:
  ```sql
  SELECT SUM(LENGTH(option_value)) FROM wp_options WHERE autoload IN ('yes','on','auto-on','auto');
  SELECT option_name, LENGTH(option_value) AS size FROM wp_options WHERE autoload IN ('yes','on','auto-on','auto') ORDER BY size DESC LIMIT 20;
  ```
  Over about 800 KB is a problem. Large entries from removed plugins can usually be deleted; for active ones, set autoload off with `wp_set_option_autoload()` (WordPress 6.4+), after a backup.
- **Slow queries**: unbounded `posts_per_page => -1`, `meta_query` on unindexed meta with `LIKE`, `orderby => rand`. Add limits, use `no_found_rows => true` when you don't paginate, and `'update_post_meta_cache' => false` when you don't read meta.
- **External HTTP calls during page load** (license checks, APIs, fonts): move them to cron or cache them in transients.
- **Object cache**: Redis or Memcached with a persistent object cache drop-in helps logged-in, WooCommerce and admin pages that page caches can't serve.
- **Cron**: many overdue events or events every minute slow random visitors. Set `DISABLE_WP_CRON` and run `wp cron event run --due-now` from a real server cron every five minutes.
- **admin-ajax and Heartbeat**: find frequent `admin-ajax.php` calls in the network panel; slow the Heartbeat in the editor or stop it on the front end.
- **PHP**: a current, supported PHP version with OPcache on.

## 3. Front end (LCP, CLS, INP)
- **LCP image**: the hero image must not be lazy-loaded, should have `fetchpriority="high"`, be served at the displayed size in WebP or AVIF, and be preloaded if a page builder hides it in CSS.
- **Render-blocking CSS and JS**: load scripts with `defer` (`'strategy' => 'defer'` in `wp_enqueue_script`), remove assets on pages that don't use them, and inline only critical CSS.
- **Fonts**: host them locally, preload the one or two used above the fold, use `font-display: swap`, and limit weights.
- **CLS**: width and height on images and iframes, reserved space for ads, embeds and cookie banners, no layout shifts from late-loading fonts.
- **INP**: long JavaScript tasks from sliders, chat widgets, trackers and page builder animations. Delay third-party scripts until interaction where the business allows.
- **Page builders** (Elementor and others): turn on their own performance features (improved asset loading, optimized DOM, lazy background images), remove unused widgets and Google Fonts, and avoid nested sections.

## 4. Caching
- Full-page cache for logged-out visitors (server, plugin or CDN). Exclude cart, checkout and my-account pages and any page that shows per-user content.
- Browser caching and compression (Brotli or gzip) for static files.
- A CDN for images and static files when visitors are far from the server.

## Report format

| Page | Metric | Before | After |
|---|---|---|---|

Then one line per change: what you changed, why, and its effect. Flag anything risky you did not change (deleting options, removing plugins) for the owner to decide.
