=== Consentory CMP ===
Contributors: consentoryio
Tags: cookie consent, consent mode, cookie banner, privacy, cookie declaration
Requires at least: 6.2
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.2.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Connect your WordPress site to Consentory for cookie consent, Google Consent Mode v2 and a cookie declaration shortcode.

== Description ==

Consentory CMP connects a WordPress site to the [Consentory consent management service](https://consentory.io/).

The plugin loads your site's published Consentory banner at the start of the WordPress head, before the normal WordPress head script queue. Banner content, purposes, blocking rules, translations, visitor choices and consent records are handled by the Consentory service.

Features:

* Configure your public Consentory site token in Settings > Consentory CMP.
* Explicitly enable or disable the hosted service. Activation alone makes no requests to Consentory.
* Load the banner synchronously, without an async or defer strategy.
* Communicate Google Consent Mode v2 signals through the configured Consentory widget.
* Add a cookie declaration with `[consentory_cookie_declaration]`.
* Add suggested text to the WordPress privacy policy helper.
* Remove local plugin settings on uninstall. Deactivation keeps settings for later use.

A Consentory account and a published website configuration for your domain are required. The plugin is free; account availability, subscriptions and hosted service functionality are governed by Consentory's service terms. The plugin does not contain a license gate or a time-limited trial. The hosted service is required for its banner, configuration and consent evidence functions.

Remove other Consentory snippets, GTM installations or generated snippet plugins before enabling this integration. Do not install two consent managers on the same page. For a site already managed through the Consentory GTM template, keep that integration or switch to this plugin; do not enable both.

Consentory cannot control trackers that execute before the WordPress head or outside the configured integration. Exclude the `consentory-cmp` and `consentory-cookie-declaration` scripts from optimization tools that delay, defer, combine or relocate scripts. Verify your theme calls both `wp_head()` and `wp_footer()`.

Consent Mode signals alone do not prevent every network request. In advanced mode, Google tags can send cookieless pings while storage consent is denied. Configure tags and purpose rules for your chosen basic or advanced setup. The plugin supplies technical controls, not a guarantee of GDPR, ePrivacy or other legal compliance.

= External service and privacy =

The administrator must enter a site token and select the service enable checkbox before this plugin loads Consentory. No Consentory service request is made simply by installing or activating the plugin, opening its settings page, or leaving it disabled. The plugin makes no WordPress-server-side telemetry or account requests.

When enabled, visitors' browsers contact `https://consentory.io`:

* `/api/embed/v2/{site-token}.js` supplies the configured banner and consent functions.
* `/api/embed/v2/{site-token}/config` supplies the site's published configuration, purposes and cookie inventory.
* `/api/embed/{site-token}/consents` receives consent decisions: a pseudonymous visitor ID, allowed purpose identifiers, decision and event type, browser language, and configuration evidence token.
* When the shortcode is used, `/api/embed/v2/{site-token}/declaration.js` and `/api/embed/v2/{site-token}/declaration` supply the public cookie declaration.

These requests necessarily expose standard network metadata such as IP address and user agent to the service infrastructure. Consentory's consent evidence payload does not include an IP address or user agent. Consult the service privacy policy for hosting, logs, retention and processing details.

The widget uses browser storage to remember choices and a pseudonymous visitor identifier. The storage keys are scoped to the site's token, with the `cookie-consent-v2-` prefix. It may manage cookies and other storage according to the site's published purposes and rules. The site owner must configure purposes, retention and vendor rules and update the site's privacy and cookie notices.

The shortcode loads its declaration script only on pages that use it. The plugin does not add public credits or backlinks of its own. Any branding within the remotely supplied banner or declaration is controlled by the Consentory service.

* [Service website](https://consentory.io/)
* [Privacy policy](https://consentory.io/privacy)
* [Service terms](https://consentory.io/subscription-terms)
* [Acceptable use](https://consentory.io/acceptable-use)
* [Support](https://consentory.io/contact)

== Installation ==

1. Install and activate Consentory CMP. The hosted service remains disabled initially.
2. Sign in to Consentory, add and verify your website domain, configure the banner and publish its configuration.
3. Copy the 24-character site token from the installation snippet. For a snippet ending in `/api/embed/v2/0123456789abcdef01234567.js`, the token is `0123456789abcdef01234567`.
4. In WordPress, open Settings > Consentory CMP and paste the token alone.
5. Read the service disclosure and enable Load Consentory, then save the settings.
6. Remove duplicate installations and test the banner in a fresh browser, including reject, accept, individual purposes and later withdrawal.
7. Add `[consentory_cookie_declaration]` to a page if you want to display the published cookie inventory.

== Frequently Asked Questions ==

= Does activation send data to Consentory? =

No. You must save a valid site token and explicitly enable the hosted service. When enabled, visitors' browsers contact Consentory as described above.

= Do I need a Consentory account? =

Yes. A published, domain-matched Consentory website configuration is required. You cannot use a token belonging to another domain.

= Can I also use the GTM template? =

Choose one installation method per site. Loading both can create duplicate banners and competing consent defaults.

= Does the plugin configure all of my tracking tags? =

No. It loads Consentory and the configured consent signals. Review your tags, their consent requirements and your site's purpose rules. Scripts running before the banner or outside the integration need separate handling.

= What happens on deactivation or uninstall? =

Deactivation stops the plugin's service loading and retains its settings. Uninstall deletes WordPress plugin settings. Existing visitor browser storage and hosted Consentory account data are not erased; manage those through the service and your privacy processes. Update tracker behavior before removing your consent integration.

= Can I use a self-hosted Consentory instance? =

This version connects to the hosted service at consentory.io only.

= Where can I get support? =

Use the plugin support forum or [Consentory support](https://consentory.io/contact). Do not post private account data or visitor consent records in public support topics.

== Screenshots ==

1. Settings screen with the site token, explicit hosted-service enablement and cookie declaration shortcode.

== Changelog ==

= 1.2.0 =
* Initial WordPress.org package with validated site-token settings, explicit service enablement, early CMP loading, cookie declaration shortcode and uninstall cleanup.
