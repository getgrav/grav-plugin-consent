# v1.0.5
## 12/02/2026

1. [](#security)
    * The hashed visitor address in the consent log now comes from Grav core, so forwarding headers (`CF-Connecting-IP`, `X-Forwarded-For`) count only when the site trusts them under `system.http_x_forwarded`.

# v1.0.4
## 10/15/2026

1. [](#bugfix)
    * **The cookie banner stopped appearing in 1.0.3.** It shows again on every theme. Thanks @saddevil16 [#4](https://github.com/getgrav/grav-plugin-consent/issues/4) [#5](https://github.com/getgrav/grav-plugin-consent/pull/5)

# v1.0.3
## 10/14/2026

1. [](#bugfix)
    * **The cookie banner printed on every sheet.** The banner, its preferences, the reopen badge and any cookie settings button now stay off paper

# v1.0.2
## 09/16/2026

1. [](#new)
    * Optional country.is lookup for country-based automatic prompting, with the EEA/UK/Switzerland preset or a custom country list. Browser lookups need no API key, cache only the country for up to an hour, and show the banner if lookup fails or times out. Outside selected countries, optional services can run automatically (default) or stay blocked until opt-in.

1. [](#bugfix)
    * Geographic scoping now controls the browser's automatic popup. Header detection uses an uncached endpoint so one visitor's country cannot be reused in cached HTML. Saved decisions and Global Privacy Control take precedence over automatic geographic allowance.

# v1.0.1
## 09/15/2026

1. [](#new)
    * Added a Spanish translation, covering both the cookie banner and the admin screens. Thanks @pmoreno-rodriguez [#2](https://github.com/getgrav/grav-plugin-consent/pull/2)

1. [](#improved)
    * Short settings like a number of days or a corner radius no longer stretch across the whole admin screen. Thanks @pmoreno-rodriguez [#1](https://github.com/getgrav/grav-plugin-consent/pull/1)

1. [](#bugfix)
    * **A consent category or service whose ID is a plain number no longer breaks the plugin.** PHP turns an ID like `2` into a number when it is used as a key, so the banner failed with a type error as soon as anything asked which category to fall back to, and a category written that way by hand in a config file was dropped without a word. IDs are now read from the category itself rather than from the key, so a numeric one behaves like any other. Thanks @pmoreno-rodriguez [#3](https://github.com/getgrav/grav-plugin-consent/issues/3)

# v1.0.0
## 09/02/2026

1. [](#new)
    * First release. Cookie consent for Grav 2.0, with the inventory of what a site stores assembled at runtime instead of hand-maintained.
    * `onConsentRegisterServices` — a plugin declares its own cookies, category, provider and durations, and the banner lists them. `on_revoke` clears them again with no JavaScript from the registering plugin.
    * `onConsentChanged` fires server-side, so a plugin can expire an `HttpOnly` cookie the browser cannot reach.
    * `onConsentRegisterCategories` for plugins that need a category of their own, and `onConsentBannerConfig` for a last pass over the client payload.
    * `Consent::granted()` / `grantedService()` / `decided()` for PHP, a `consent` Twig global, `consent_granted()`, `consent_link()` and `consent_banner()` functions, and a `{% consent %}` block tag with an optional `{% else %}` for embeds.
    * `window.gravConsent` and a `consent:changed` DOM event, replayed once on load so late scripts never miss a decision.
    * Two render modes: `cached` keeps the HTML identical for every visitor and is safe behind a CDN; `dynamic` keeps blocked scripts out of the source and sets `Vary: Cookie`.
    * Auto-blocking, off by default, with a catalogue of ~40 known third parties. Vendors it finds are remembered, so every page's banner describes the whole site.
    * Google Consent Mode v2 signals, with a configurable category mapping.
    * Global Privacy Control honoured by default, from both the `Sec-GPC` header and `navigator.globalPrivacyControl`.
    * Optional geographic scoping, reading a country header rather than bundling an IP database, and failing towards showing the banner.
    * A decision log that can actually demonstrate consent — monthly JSONL, hashed IP and user agent, automatic pruning, CSV export.
    * Admin Next integration: a Consent log page, a read-only inventory field, and a full settings form.
    * `bin/plugin consent log` for the same three things from a terminal.
    * Self-contained CSS driven by `--consent-*` custom properties, inheriting the theme's font by default and following a `data-theme` toggle. Every template is overridable.
