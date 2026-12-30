---
name: woocommerce-extension-dev
description: Build or fix WooCommerce extensions that work with current WooCommerce - HPOS order storage, the block-based Cart and Checkout, product and order CRUD, cart fees and price changes, emails and B2B rules. Use when writing or reviewing any plugin code that touches WooCommerce products, carts, checkout, orders or customers.
---

# WooCommerce extension development

Most broken WooCommerce extensions break for the same three reasons: they read orders as posts, they only hook into the old shortcode checkout, or they change prices in the wrong hook. Avoid all three.

## Plugin header and compatibility

```php
/**
 * Plugin Name: My Extension
 * Requires Plugins: woocommerce
 * WC requires at least: 8.0
 * WC tested up to: 9.9
 */

add_action( 'before_woocommerce_init', function () {
	if ( class_exists( \Automattic\WooCommerce\Utilities\FeaturesUtil::class ) ) {
		\Automattic\WooCommerce\Utilities\FeaturesUtil::declare_compatibility( 'custom_order_tables', __FILE__, true );
		\Automattic\WooCommerce\Utilities\FeaturesUtil::declare_compatibility( 'cart_checkout_blocks', __FILE__, true );
	}
} );
```

Only declare compatibility after you have made the code compatible (below). Check WooCommerce is active before using its classes: `class_exists( 'WooCommerce' )` on `plugins_loaded`.

## Orders (HPOS)
- Get orders with `wc_get_order( $id )` and `wc_get_orders( $args )`, never `get_post()`, `WP_Query` or `get_posts()` on `shop_order`.
- Read and write order data with the CRUD methods: `$order->get_meta( 'key' )`, `$order->update_meta_data( 'key', $value )`, then `$order->save()`. Never `get_post_meta()` / `update_post_meta()` on an order ID.
- Admin screens: the orders list may be `admin.php?page=wc-orders`, not `edit.php?post_type=shop_order`. Hook columns with `manage_woocommerce_page_wc-orders_columns` as well as the legacy hooks, and meta boxes with `wc_get_page_screen_id( 'shop-order' )`.
- Use `OrderUtil::custom_orders_table_usage_is_enabled()` only when you truly need to branch.

## Products
- `wc_get_product( $id )`, then getters and setters (`get_price()`, `set_regular_price()`, `get_meta()`, `update_meta_data()`, `save()`).
- Variations are separate products: `$product->get_children()` and `wc_get_product( $variation_id )`.
- Stock: `wc_update_product_stock()` or `$product->set_stock_quantity()` then `save()`; never write `_stock` meta directly.

## Cart, prices and fees
- Change cart item prices in `woocommerce_before_calculate_totals` with `$cart_item['data']->set_price()`. Guard against running twice: `if ( did_action( 'woocommerce_before_calculate_totals' ) >= 2 ) return;` and skip in admin unless doing AJAX.
- Add fees in `woocommerce_cart_calculate_fees` with `$cart->add_fee( $name, $amount, $taxable )`.
- Shipping: write a shipping method class or filter `woocommerce_package_rates`; remember rates are cached per package, so clear `WC()->session` shipping cache when your condition changes.
- Format money with `wc_price()` and parse with `wc_format_decimal()`; never round with PHP floats for display.

## Block Checkout (Cart and Checkout blocks)
- Hooks like `woocommerce_checkout_fields`, `woocommerce_after_order_notes` and `woocommerce_checkout_process` do **not** run on the block checkout.
- Add checkout fields with `woocommerce_register_additional_checkout_field()` (WooCommerce 8.9+), which works on blocks and saves to the order.
- Validate and act on block orders with `woocommerce_store_api_checkout_update_order_from_request` and `woocommerce_store_api_checkout_order_processed`; the classic equivalents are `woocommerce_checkout_create_order` and `woocommerce_checkout_order_processed`. Support both.
- Expose extra cart data to blocks with `woocommerce_store_api_register_endpoint_data()`.
- Test every feature with both the block checkout and the `[woocommerce_checkout]` shortcode.

## Customers and B2B
- Customer data: `new WC_Customer( $user_id )` with getters; guest orders have no user.
- Role-based rules (wholesale prices, approval, hidden stock) should run server-side in price, purchasability (`woocommerce_is_purchasable`) and visibility filters, never only by hiding buttons with CSS or JavaScript.
- Cached pages: logged-in and role-specific prices must not be served from a full-page cache; set the right cookies or `DONOTCACHEPAGE` where needed.

## Emails
- Extend `WC_Email` and register it with the `woocommerce_email_classes` filter so store owners can enable, disable and edit it in settings.
- Templates go in `templates/emails/` and can be overridden by the theme through `wc_get_template()`.

## Before you call it done
- Test with HPOS on and off (WooCommerce > Settings > Advanced > Features), with block and classic checkout, as a guest and a logged-in customer, and with a variable product.
- No PHP notices with `WP_DEBUG` on.
- Check the order in the admin after checkout: totals, meta, notes and emails.
