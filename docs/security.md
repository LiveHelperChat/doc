---
id: security
title: Security
sidebar_label: Security
---

## Quick security review (`system/update`)

You can run a quick built-in security review of your installation at any time by going to:

> System configuration > Live Helper Chat update information (`system/update`)

The **Status/security checks** table automatically highlights issues sorted by severity (errors first, then warnings, then passing checks) with direct links to the relevant settings. It reviews:

* **Strong secret hash** — checks that [`secrethash`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L12) is at least 50 characters long (see [Secret hash](#secret-hash)).
* **Strong export hash** — checks that `export_hash` is either empty (export disabled) or at least 50 characters long (see [Export hash](#export-hash)).
* **Trusted host** — checks that [`trusted_host_patterns`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L48-L49) is configured (see [Trusted hosts and Site address](#trusted-hosts-and-site-address)).
* **Site address & HTTPS** — checks that [`site_address`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L39) is set and uses `https://` (see [Trusted hosts and Site address](#trusted-hosts-and-site-address)).
* **Auto login** — warns if [auto login](users/auto-login.md) is enabled, flags weak autologin secrets (fewer than 32 characters), and shows the number of predefined login links (`user/autologinconfig`).
* **Debug output** — flags if [`debug_output`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L13) is enabled in `settings/settings.ini.php` (see [Debug](debug.md)).
* **iFrame embedding** — warns if [`allow_iframe`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L40-L41) is enabled (which sets `SameSite=None` on session cookies) and shows the configured `allow_iframe_domain`.
* **Password policy** — checks minimum password length (`>= 8`), failed login attempt limit, password expiration, and login IP restriction (see [Password requirements](users/password-requirements.md), `user/passwordrequirements`).
* **One login per account** — checks whether [`one_login_per_account`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L27) is enabled in `settings/settings.ini.php`.
* **Back office URL** — checks whether the default `site_admin` back-office URL in [`default_admin_site_access`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L35) has been replaced with a custom site access (see [How to limit/protect back office access](#how-to-limitprotect-back-office-access)).
* **Administrators** — reports the number of enabled administrator accounts and warns if any administrator still has autologin enabled (see [Users](users/users.md), `user/userlist`).
* **Rest API** — reports active API keys, checks whether username/password Rest API login is disabled ([`disable_rest_api_by_user`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L26)), and warns if any API key user can still log in with a password or autologin (see [Rest API](development/rest-api.md), `abstract/list/RestAPIKey`).
* **Mobile app notifications** — warns if [mobile application](mobile.md) / XML API access is enabled (`mobile/settings`).
* **Log files public access** — checks whether `cache/default.log` is writable and verifies from the browser that `cache/default.log` and rotated log files (`default.log.1`–`default.log.5`) are not publicly reachable over HTTP (see [Nginx configuration tips](nginx-configuration-tips.md)).

## Secret hash

Since version 3.97, the secret hash was too weak for modern security purposes. If you have an existing installation, I suggest changing it to a string of at least 50 characters. 80 characters is recommended, and the string should include special characters.

```
https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L12
```

## Trusted hosts and Site address

In version 3.97, there are a few new settings. If you are missing them, you can add them to your `settings/settings.ini.php` file under the `site` section.

It will avoid Live Helper Chat in some circumstances generate URL pointing to third party website.

```shell
'site_address' => 'https://demo.livehelperchat.com',
'trusted_host_patterns' => [
     '^demo\.livehelperchat\.com$', // Explicit domain
     '^.+\.livehelperchat\.com$',   // Any subdomain
],
```

Location in default configuration

```
https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L39
https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L48-L49
```

## How to limit/protect back office access

Few things

* Remove `index.php` from [URL](development/remove-index-php.md)
* Limit what URL's are exposed to the [public, nginx example](nginx-configuration-tips.md)
* Disable mobile app access. In `mobile/settings` do not enable `Enable mobile application and mobile notifications`
* Disable [`disable_rest_api_by_user`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L26) It will disable mobile app also.
* Limit Rest API and `site_admin` via apache E.g

```apacheconf
<Location "/site_admin/">
    SetEnvIf X-Forwarded-For "192.168.1.2" Remi
    <RequireAny>
        Require env Remi
        Require ip 192.168.1.2/32
    </RequireAny>  
</Location>
#Allow sso for crm
<Location ~ "/site_admin/ssoprovider/.*">
    SetEnvIf X-Forwarded-For "192.168.1.2" Remi
    <RequireAny>
        Require env Remi
        Require ip 192.168.1.2/32
    </RequireAny>   
</Location>
#Allow Rest API
<Location ~ "/restapi/.*">
    SetEnvIf X-Forwarded-For "192.168.1.2" Remi
    <RequireAny>
        Require env Remi
        Require ip 192.168.1.2/32
    </RequireAny>  
</Location>
```
* Change default back office url `site_admin` to something else. This step has to be done after an installation. Before doing any changes please [disable cache](debug.md#disabling-cache)
  * Change `site_admin` to something else in https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L35
  * Change `site_admin` to something else in https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L97
  * Change `site_admin` to something else in https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L790
* [Clear cache](system/clearing-cache.md#clear-cache) after those steps

## Export hash

As with `secrethash`, the same situation applies to the `Export hash`.

The Export hash can be changed in:

> System configuration > Live Help configuration > Chat configuration > Misc > Chats export secret hash

Set it to a length of at least 50 characters.

## Content Security Policy (CSP)

Live Helper Chat sends a `Content-Security-Policy` HTTP header on private (permission-protected) and back-office routes.

* `frame-ancestors 'self'` (plus `allow_iframe_domain` if configured) is sent on all permission-protected and `site_admin` routes to prevent clickjacking.
* On routes that require user permissions, `script-src`, `style-src`, and `connect-src` directives are also enforced by default to restrict where JavaScript, CSS, and AJAX/WebSocket requests can be loaded from or sent to.

### Configuration in `settings/settings.ini.php`

CSP is enabled by default even if the [`csp`](https://github.com/LiveHelperChat/livehelperchat/blob/5cc78ea50bb5dcbce325f3cee61d21f7aa04e5d5/lhc_web/settings/settings.ini.default.php#L42-L47) block is not yet present in your `settings/settings.ini.php`. To customize or disable it, add the `csp` array under the `site` section:

```php
'csp' => array(
    'enabled' => true,
    'script_src' => "'self' 'unsafe-inline' 'unsafe-eval' https://maps.googleapis.com",
    'style_src' => "'self' 'unsafe-inline'",
    'connect_src' => "'self' https://maps.googleapis.com",
),
```

How each setting works:

* `enabled` — set to `false` to disable `script-src`, `style-src`, and `connect-src` (`frame-ancestors` remains active).
* `script_src` — allows external `<script src="...">` files only from the same origin (`'self'`) and Google Maps (`https://maps.googleapis.com`). `'unsafe-inline'` and `'unsafe-eval'` are included because Live Helper Chat templates and AngularJS rely on inline scripts and expression evaluation. Any script from another domain is blocked.
* `style_src` — allows external stylesheets only from `'self'` while permitting inline `<style>` tags and `style="..."` attributes (`'unsafe-inline'`).
* `connect_src` — restricts `XMLHttpRequest` (AJAX), `fetch()`, `WebSocket`, `EventSource`, and `sendBeacon()` calls to `'self'` and `https://maps.googleapis.com`.
* Setting any directive (`script_src`, `style_src`, or `connect_src`) to an empty string (`''`) omits that directive from the header.

### Adding external domains

If your installation uses features or extensions that communicate with external origins from the browser, append those origins to the corresponding directive in `settings/settings.ini.php`:

* **NodeJS / Centrifugo / WebSocket helper** on a separate subdomain or port: add its origin (for example `wss://ws.example.com`) to `connect_src`.
* **Custom admin themes, fonts, CDNs, or extensions**: add their domains to `script_src`, `style_src`, or `connect_src` as needed.

### Per-view CSP rules in `module.php`

Individual module views (including custom extensions) can append origins only for that specific route by defining a `csp` array in `$ViewList` inside `module.php`. For example, `system/update` allows `https://livehelperchat.com` in `connect_src` only on the update page rather than globally:

```php
$ViewList['update'] = array(
    'params' => array(),
    'uparams' => array('action','scope'),
    'functions' => array( 'performupdate' ),
    'csp' => array(
        'connect_src' => 'https://livehelperchat.com'
    )
);
```

## Blocking BBCode tags for visitors

Visitors can include [BBCode](chat/bbcode.md) tags directly in chat messages. Disabling tags that visitors do not need reduces the risk of external tracking images (`[img]`), phishing or malicious links (`[url]`), unwanted embeds (`[youtube]`), or spoofed interactive elements in the operator back office.

You can configure BBCode restrictions in:

> System configuration > Live Help configuration > Automation > BBCode configuration (`system/bbcode`)

For each BBCode tag you can independently check:

* **Disable for visitor messages** — prevents the tag from being rendered in visitor messages and hides it from the visitor BBCode toolbar.
* **Disable for operator messages** — prevents the tag from being rendered in operator messages and hides it from the operator editor toolbar.

Common tags to consider disabling for visitors if you do not need them:

* `[img]` — prevents visitors from embedding external images (which can leak operator IP addresses or trigger external requests).
* `[url]` — disables clickable `[url]` links from visitors.
* `[youtube]` — prevents embedded YouTube iframes.
* `[paypal]`, `[link_trigger]`, `[button_action]`, `[survey]`, `[fupload]`, `[baseurl]`, `[loc]` — interactive or system-oriented tags generally meant for operators/bots rather than visitors.

### Whitelisting allowed URL domains for visitors

Under the `[url]` option on the same **BBCode configuration** page, you can configure a domain whitelist for visitor messages:

```text
example.com,support.example.org||⚠️ Disallowed Link ⚠️: {url}
```

* List allowed domains separated by commas (subdomains of listed domains are also allowed).
* Append `||` followed by a message template containing `{url}` as the placeholder.
* Any URL in a visitor message that does not match the whitelist is automatically defanged (`https[:]//` and `[.]`) and displayed with your placeholder instead of a clickable link.
