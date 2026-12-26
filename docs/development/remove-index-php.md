---
id: remove-index-php
title: How to remove index.php from URL?
sidebar_label: Remove index.php
---

By default, URLs contain `index.php`, e.g. `https://example.com/index.php/site_admin/user/login`. With `force_virtual_host` enabled, Live Helper Chat generates them without it: `https://example.com/site_admin/user/login`.

## Enabling `force_virtual_host`

1. Make sure your web server sends all requests to `index.php`. See [Apache](#apache) or [Nginx](#nginx).
2. Open `https://example.com/site_admin/user/login`. If the login page does not load, fix the web server configuration first.
3. In the `settings/settings.ini.php` file, change:

    ```php
    'force_virtual_host' => false,
    ```

    to:

    ```php
    'force_virtual_host' => true,
    ```

4. [Clear the cache](../system/clearing-cache.md).

:::note
`force_virtual_host` only changes the URLs Live Helper Chat generates. Old URLs with `index.php` still work, so existing embed codes are not affected. To block them, enable [`strict_url`](#allowing-only-one-url-form-strict_url).
:::

## Allowing only one URL form (`strict_url`)

Available since version 5.09.

Live Helper Chat ignores everything in the path up to `index.php`. Without `strict_url`, all of these open the same login page:

* `/site_admin/user/login`
* `/index.php/site_admin/user/login`
* `/webhooks/incoming/index.php/site_admin/user/login`
* `/%73ite_admin/user/login`

This matters if you [restrict the back office by path](../security.md#how-to-limitprotect-back-office-access) in a web server, proxy or firewall. A rule for `/site_admin/` does not match `/index.php/site_admin/`, so the restriction can be bypassed.

To allow only the first form, enable both options in the `site` section of `settings/settings.ini.php`. Existing installations have to add the `strict_url` line:

```php
'force_virtual_host' => true,
'strict_url' => true,
```

`strict_url` has no effect if `force_virtual_host` is `false`.

These URLs then return `404`:

| URL | Reason |
|---|---|
| `/index.php/site_admin/user/login` | `index.php` anywhere in the path, including encoded |
| `//site_admin/user/login`, `/site_admin//user/login` | Empty segment before the module or view |
| `/%73ite_admin/user/login` | Encoded site access, module or view |
| `/xx/user/login` | Two-letter prefix which is not in `available_site_access` |

Parameters after the module and view can still contain encoded characters, and query strings are not checked.

### Before enabling

Anything that still uses `/index.php/` in its URL stops working. Search your web server access log for `index.php` and update:

* Widget embed codes on your websites (`lhc_base_url:'//example.com/index.php/'` becomes `lhc_base_url:'//example.com/'`).
* Webhook URLs registered in third-party services.
* REST API clients and the mobile app. In the app, uncheck "Append index.php to address".
* Bookmarks and links in your own systems.

### Checking that it works

```shell
# Expected 200, or 403 if your IP is not allowed
curl -s -o /dev/null -w '%{http_code}\n' https://example.com/site_admin/user/login

# Expected 404, or 403 if a web server rule blocks it first
curl -s -o /dev/null -w '%{http_code}\n' https://example.com/index.php/site_admin/user/login
curl -s -o /dev/null -w '%{http_code}\n' https://example.com/webhooks/incoming/index.php/site_admin/user/login
```

## Apache

The `.htaccess` file is included in the `lhc_web` folder. If yours is missing or outdated, create it in the same folder as `index.php`. It also works if Live Helper Chat is installed in a subfolder. `mod_rewrite` and `mod_headers` have to be enabled, and `AllowOverride All` set for the folder.

```apacheconf
AddType application/wasm .wasm

<Files ~ "\.(gif|jpe?g?|png|bmp|swf|css|js|svg|otf|eot|ttf|woff|woff2|swf|mp3|ogg|wasm|wav|pdf|ico|txt)$">
  Header always Set Access-Control-Allow-Origin "*"
  Header always Set Access-Control-Allow-Methods: "GET, POST, OPTIONS, PUT, DELETE"
  Header always Set Access-Control-Allow-Headers: "Origin, X-Requested-With, Content-Type, Accept, API-Key, Authorization"
</Files>

# If above section does not work, try this one
# <Files ~ "\.(gif|jpe?g?|png|bmp|swf|css|js|svg|otf|eot|ttf|woff|woff2|swf|mp3|ogg|wasm|wav|pdf|ico|txt)$">
#  Header Set Access-Control-Allow-Origin "*"
#  Header Set Access-Control-Allow-Methods: "GET, POST, OPTIONS, PUT, DELETE"
#  Header Set Access-Control-Allow-Headers: "Origin, X-Requested-With, Content-Type, Accept, API-Key, Authorization"
# </Files>

RewriteEngine On
RewriteCond %{HTTP:Authorization} ^(.*)
RewriteRule .* - [e=HTTP_AUTHORIZATION:%1]

# No directory listings
Options -Indexes

# Apache port of the recommended nginx config, same evaluation order:
#   1) static assets are served from disk
#   2) private folders are never reachable directly
#   3) everything else goes to the index.php front controller
# Paths are relative to this .htaccess folder (never start them with "/"),
# so the rules also work if the app is deployed into a sub-directory.

# 1. Static files: design/*, extension/<ext>/design/*,
#    cache/compiledtemplates/*.css|js and uploads in var/*
RewriteRule \.(gif|jpe?g|png|bmp|css|js|svg|otf|eot|ttf|woff|woff2|mp3|ogg|wasm|wav|pdf|ico|txt)$ - [L]

# 2. Private folders (nginx: albums|bin|var|lib|cache|doc|settings|pos|modules)
#    plus the remaining app sources. Never execute/disclose anything from them.
RewriteRule ^(albums|bin|var|lib|cache|doc|settings|pos|modules|extension|translations|cli|tests|ezcomponents|node_modules)(/|$) - [F,L]

# Uncomment if you are planning to do updates through upgrade.php script directly
# RewriteRule ^upgrade\.php$ - [L]

# 3. Front controller: site_admin/, chat/, file/, restapi/, mailconv/ ...
RewriteRule ^ index.php [L]

DirectoryIndex index.php
```

### Encoded slashes (`%2F`)

Some URLs contain an encoded slash, e.g. the page to return to after login: `/site_admin/user/login/(r)/...%2F...`. By default, Apache returns `404` for them. To allow them, add `AllowEncodedSlashes NoDecode` to the virtual host:

```apacheconf
<VirtualHost *:80>
    DocumentRoot /var/www/html
    AllowEncodedSlashes NoDecode
</VirtualHost>
```

* Add it to every `<VirtualHost>`, including `*:443`. Virtual hosts do not inherit it from the main configuration, and it does not work in `.htaccess`.
* Use `NoDecode`, not `On`. With `On`, Apache treats `%2F` as a real folder separator.
* Enable [`strict_url`](#allowing-only-one-url-form-strict_url) together with it if you restrict access by path. URLs such as `/webhooks/incoming/x%2Findex.php%2Fsite_admin%2Fuser%2Flogin` are no longer rejected by Apache itself.

## Nginx

Refer to [Nginx configuration tips](../nginx-configuration-tips.md). Encoded slashes work without additional configuration.
