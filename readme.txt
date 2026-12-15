=== Flamingo ===
Contributors: rocklobsterinc, takayukister, megumithemes, itpixelz
Tags: bird, contact, mail, crm
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Donate link: https://contactform7.com/donate/
Requires at least: 7.2
Requires PHP: 8.3
Tested up to: 7.1
Stable tag: 2.6.3

A trustworthy message storage plugin for Contact Form 7.

== Description ==

Flamingo is a message storage plugin originally created for [Contact Form 7](https://wordpress.org/plugins/contact-form-7/), which doesn't store submitted messages.

After activation of the plugin, you'll find **Flamingo** on the WordPress admin screen menu. All messages through contact forms are listed there and are searchable. With Flamingo, you no longer need to worry about losing important messages due to mail server issues or misconfiguration in mail setup.

For more detailed information, please refer to the [Contact Form 7 documentation page](https://contactform7.com/save-submitted-messages-with-flamingo/).

= Privacy Notices =

This plugin stores submission data collected through contact forms, which may include the submitters' personal information, in the database on the server that hosts the website.

== Installation ==

1. Upload the entire `flamingo` folder to the `/wp-content/plugins/` directory.
1. Activate the plugin through the 'Plugins' menu in WordPress.

== Frequently Asked Questions ==

== Screenshots ==

== Changelog ==

= 2.7.0 =

* Bumps PHP requirement to 8.3, WordPress requirement to 7.2, respectively.
* Adds "Exit if accessed directly" logic to all PHP files.
* Improves list tables in admin screens.

= 2.6.4 =

* Confirmed WordPress 7.1 compatibility.

= 2.6.3 =

* Security enhancement: Assigns specific capabilities to the custom post types and taxonomies.

= 2.6.2 =

* Security enhancement: Blocks a potential bypass of a known spreadsheet vulnerability.
* Updates Node modules.
* Confirmed WordPress 7.0 compatibility.

= 2.6.1 =

* Updates Node modules.
* Confirmed WordPress 6.9 compatibility.

= 2.6 =

* Bumps up the minimum required WordPress version to 6.7.
* Fixes errors reported by PCP.
* Performs a tune-up for the cron job scheduling.
