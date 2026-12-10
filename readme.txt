=== Alpha Single Product For Elementor ===
Author: ali7ali
Contributors: ali7ali
Tags: single-product, elementor,  woocommerce, product, page builder
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.3.1
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Easily display and customize a single WooCommerce product anywhere on your website using Elementor.

== Description ==
Alpha Single Product For Elementor allows you to showcase a single WooCommerce product anywhere on your website. It integrates seamlessly with Elementor, providing an intuitive and flexible experience for WordPress users.

**Key Features**
* Fully customizable product widget
* Direct product search for faster setup
* Responsive live editing
* Compatible with Elementor and WooCommerce

Elementor Website Builder includes powerful responsive tools, allowing you to create visually stunning websites. This plugin extends that functionality by giving you full control over the appearance of single product displays.

= Demo =
Check out the live demo of this widget [here](https://ali-ali.org/project/alpha-single-product-for-elementor/).

= Contributing and Reporting Bugs =
You can contribute to the development of this plugin on GitHub: [GitHub Repository](https://github.com/ali7ali/Alpha-Single-Product-For-Elementor)

= Support =
For support, use the WordPress.org forums or report bugs on [GitHub Issues](https://github.com/ali7ali/Alpha-Single-Product-For-Elementor/issues/new/choose).

== Installation ==

= Minimum Requirements =
* WordPress 6.0 or greater
* PHP version 7.4 or greater
* MySQL version 5.0 or greater

= Recommended Configuration =
* PHP version 8.1 or greater
* MySQL version 5.6 or greater
* WordPress memory limit of 128 MB or greater

= Installation Steps =
1. Ensure you have the [Elementor Website Builder](https://wordpress.org/plugins/elementor/) and [WooCommerce](https://wordpress.org/plugins/woocommerce/) plugins installed and activated.
2. Log in to your WordPress Dashboard.
3. Navigate to `Plugins > Add New`.
4. Search for 'Alpha Single Product For Elementor'.
5. Click `Install Now` and then `Activate`.

Manual Installation:
1. Upload the plugin directory to `/wp-content/plugins/`.
2. Activate the plugin via the Plugins screen in WordPress.

== Changelog ==

= 1.3.1 =
* Keep WooCommerce action labels for products that cannot be added directly to the cart.
* Tested with WordPress 7.2.

= 1.3.0 - 2026-06-15 =
* Compatibility for WordPress 7.0.
* Compatibility for Elementor 4.x.
* Increased product dropdown limit to 50.
* Removed duplicate 'wc_add_to_cart_params' filter in render.
* Switched to per-widget CSS loading (register + get_style_depends).
* Added .editorconfig and .gitignore.
* Removed the editor-only placeholder styling so the real product preview can render in Elementor.
* Added PHPCS and POT generation GitHub Actions workflows.

= 1.2.0 =
* Optional placeholder state so pages don't appear blank when no product is selected.

= 1.1 =
* Compatibility for WP 6.8
