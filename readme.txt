=== Paid Memberships Pro - Slack Integration ===
Contributors: strangerstudios, nikv, dlparker1005
Tags: paid memberships pro, pmpro, slack, notifications
Requires at least: 5.6
Tested up to: 7.2
Stable tag: 1.2.1

Slack integration for the Paid Memberships Pro plugin

== Description ==

Send notifications to a Slack channel when a user checks out, when a membership expires, or when a membership is cancelled on your site.

== Installation ==

= Download, Install and Activate! =
1. Upload the `pmpro-slack` directory to the `/wp-content/plugins/` directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.
1. The settings page is at Settings --> PMPro Slack in the WP dashboard.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the issues section of GitHub and we'll fix it as soon as we can. Thanks for helping. https://github.com/strangerstudios/pmpro-slack/issues

= I need help installing, configuring, or customizing the plugin. =

Please visit our premium support site at http://www.paidmembershipspro.com for more documentation and our support forums.

== Changelog ==
= 1.2.1 - 2026-12-08 =
* BUG FIX: Fixed the Settings link on the Plugins page and the activation notice not appearing. #16 (@dparker1005)
* BUG FIX: Checkout notifications now use the site's currency format instead of always showing "$". #17 (@dparker1005)
* BUG FIX: Slack request errors are now written to the PHP error log instead of being printed into the page during checkout, gateway webhooks and cron, and rejected webhook requests (for example, a revoked webhook) are now logged too. #18 (@dparker1005)
* BUG FIX: Fixed selectWoo assets not loading on sites with a non-standard plugins directory, and limited them to the settings page. #19 (@dparker1005)
* BUG FIX: Fixed Slack notifications breaking when a level name or user name contains "&" or "+". #20 (@dparker1005)

= 1.2 - 2026-11-19 =
* FEATURE: Added settings to send Slack notifications when a membership expires or is cancelled, alongside the existing checkout notification. #15 (@dparker1005)

= 1.1.3 - 2026-09-29 =
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #14 (@dparker1005)

= 1.1.2 - 2026-05-04 =
* ENHANCEMENT: Improved translation support across the settings page and plugin row links by wrapping strings in proper i18n functions and correcting the text domain. #13 (@dparker1005)
* BUG FIX: Slack notifications now send for offsite gateways (Stripe Checkout, PayPal Standard, 2Checkout) where the user is not logged in when `pmpro_after_checkout` fires asynchronously from a webhook or IPN. #12 (@dparker1005)
* BUG FIX: Fixed the "Something went wrong" error echo so it now outputs the actual error message returned by the Slack webhook request instead of the literal string `$error_message`. #12 (@dparker1005)
* BUG FIX: Fixed a stray double quote in the levels-to-notify `<select>` `name` attribute on the settings page and added missing `esc_attr()` / `esc_html()` on rendered level IDs and names. #13 (@dparker1005)

= 1.1.1 - 2023-03-22 =
* BUG FIX/ENHANCEMENT: Adding compatibility with PMPro Multiple Memberships Per User.
* BUG FIX: Resolved PHP warning when checking out without having any levels set on the PMPro Slack settings page.

= 1.1 - 2020-01-02 =
* BUG FIX: Fixed issue where purchase details would not be sent in Slack notification.
* ENHANCEMENT: Changed level select field to use SelectWoo.
* REFACTOR: Moved code into separated files.

= 1.0 =
* Initial version.
