=== HDWebmobile Custom Order Numbers ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: order number, custom order number, order prefix, sequential order number, order id
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Give your orders a custom display number with a prefix, a suffix, zero padding and a starting offset, shown in the admin, emails and My Account.

== Description ==

HDWebmobile Custom Order Numbers changes the order number WooCommerce shows everywhere -- the admin order list and screen, order emails, and My Account -- to your own format: a prefix like "ORD-", a suffix, a minimum digit count with zero-padding, and a starting-number offset so your first order doesn't have to display as "#1".

= Key Features =
* Prefix, suffix, zero-padding, and a starting-number offset
* Applies everywhere WooCommerce shows an order number: admin, emails, My Account
* A live preview of the format while you configure it
* Zero risk of a custom number ever going out of sync with the real order -- it's derived, not stored

= Technical & Security Highlights =
* **A display label only.** The custom number is built from the real order ID, so it can never collide or drift. WooCommerce still uses the real order ID and key internally.
* **No new lookup pages.** Orders are still found and opened only through WooCommerce's own admin screens.
* **Settings saved through the WordPress Settings API.**
* **Block and classic Checkout.** It works on the order after it is created, so orders from the block-based and the classic Checkout are handled the same way.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* One global format for the whole store -- no per-year or per-status numbering schemes
* No "search orders by custom number" admin feature in this version
* Changing the format changes how existing orders display immediately; it does not rewrite anything stored

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-custom-order-numbers/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-custom-order-numbers/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-custom-order-numbers` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Custom Order Numbers** to set your format.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. It works on the order after it is created, so orders from the block-based and the classic Checkout are handled the same way.

= Will it work with my theme? =
It changes the order number WooCommerce shows everywhere (My Account, emails, admin), so your theme makes no difference.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Set your format =
On the Custom Order Numbers tab, enter a prefix, suffix, minimum digit count, and starting offset. The preview updates to show exactly how a sample order would display.

= 2. It applies everywhere automatically =
No further setup -- the new format appears immediately in the admin order list, the Edit Order screen, order emails, and the customer's My Account order history.

== Screenshots ==

1. The Custom Order Numbers settings tab with its live preview.
2. A custom-formatted order number in the admin order list.
3. The same order number in a customer's order email.

== Changelog ==

= 1.0.0 =
* Initial release: prefix/suffix/padding/offset order-number formatting via WooCommerce's own woocommerce_order_number filter, settings-API-only configuration.
