---
id: auto-login
title: Auto login
---

## Introduction

The auto-login feature allows you to configure automatic login functionality. With this feature, you can log in to LHC using a simple link. For this reason, a secret hash needs to be generated. Use cases include quick access to the LHC back office from other web systems.

> "System configuration" => "Auto login settings"

### Auto-Login Settings

General settings for auto-login.

![](/img/user/auto-login.jpg)

In this window, you need to configure two settings after installation:

*   Enable the auto-login feature.
*   Change the secret hash. Enter a random text with a minimum length of 32 characters. Shorter secrets (10 characters or more) saved in older versions keep working.

These are all the changes that need to be done within LHC itself. Now, we can proceed to generate the auto-login link.

```php
<?php echo generateAutoLoginLink(array('r' => 'chat/chattabs', 'u' => 1, /* 'l' => 'admin', */ 't' => 60, 'secret_hash' => 'YOUR_SECRET_HASH'))?>
```

*   `r` - Represents the URL. It should be the module URL without the `site_admin` prefix. It can also be in the format `chat/single/5993`.
*   `u` - Represents the User ID under which the user should be logged in. You can find the User ID in the users list.
*   `l` - Represents the user login/username. It's optional. You have to pass either `u` or `l`, but NOT both at the same time. If the username contains a comma, use `u` instead.
*   `t` - Represents how long the auto-login link should be valid, in seconds from its generation. In the example above, the link is valid for 60 seconds. If omitted, the link is valid for 300 seconds. The maximum is 3600 seconds. Pass the number of seconds, not a Unix timestamp. Links without an expiry time are not accepted. A link can be used more than once until it expires, so keep this value short.
*   `secret_hash` - This is the secret hash from the LHC back office. It's a random string you entered previously.

That's all. This function will return the link, excluding the location where LHC is installed. For example, if you have installed the chat in a subdirectory, the link should look like this. We log in the user based on the User ID here. The link is valid for 60 seconds.

```php
<a target="_blank" href="http://example.com/chat/<?php echo generateAutoLoginLink(array('r' => 'chat/chattabs', 'u' => 1, 't' => 60, 'secret_hash' => 'YOUR_SECRET_HASH'))?>">Login me</a>
```

If the chat is installed as a subdomain, the link generation code could look like this. We log in the user based on the username. The link is valid for 60 seconds.

```php
<a target="_blank" href="http://support.example.com/<?php echo generateAutoLoginLink(array('r' => 'chat/chattabs', 'l' => 'admin', 't' => 60, 'secret_hash' => 'YOUR_SECRET_HASH'))?>">Login me</a>
```

Full example for LHC versions newer than 4.85v:

```php
<?php
function generateAutoLoginLink($params)
{
    $dataRequest = array();
    $dataRequestAppend = array();

    // Destination URL
    if (!empty($params['r'])) {
        $dataRequest['r'] = $params['r'];
        $dataRequestAppend[] = '/(r)/' . rawurlencode(base64_encode($params['r']));
    }

    // User ID
    if (isset($params['u']) && is_numeric($params['u'])) {
        $dataRequest['u'] = $params['u'];
        $dataRequestAppend[] = '/(u)/' . rawurlencode($params['u']);
    }

    // Username
    if (isset($params['l'])) {
        $dataRequest['l'] = $params['l'];
        $dataRequestAppend[] = '/(l)/' . rawurlencode($params['l']);
    }

    if (!isset($params['l']) && !isset($params['u'])) {
        throw new Exception('Username or User ID has to be provided');
    }

    // Random value, makes every link unique
    $nonce = bin2hex(random_bytes(16));
    $dataRequest['n'] = $nonce;
    $dataRequestAppend[] = '/(n)/' . rawurlencode($nonce);

    // Link lifetime in seconds. Default 300 s, maximum 3600 s
    $ttl = isset($params['t']) && is_numeric($params['t']) ? (int)$params['t'] : 300;
    $ttl = max(1, min($ttl, 3600));
    $ts = time() + $ttl;
    $dataRequest['t'] = $ts;
    $dataRequestAppend[] = '/(t)/' . rawurlencode($ts);

    $hashValidation = hash_hmac('sha256', implode(',', $dataRequest), $params['secret_hash']);

    return "index.php/user/autologin/{$hashValidation}" . implode('', $dataRequestAppend);
}
?>

<a target="_blank" href="http://dev.livehelperchat.com/<?php echo generateAutoLoginLink(array('r' => 'chat/chattabs', 'u' => 1, 't' => 60, 'secret_hash' => 'YOUR_SECRET_HASH'))?>">Login me</a>
```

#### LHC 4.85v and older

Use this function only with LHC 4.85v and older. Newer versions reject its links. Here `t` is a Unix timestamp, for example `time() + 60`, and a link without `t` never expires.

```php
<?php
function generateAutoLoginLink($params){

    $dataRequest = array();
    $dataRequestAppend = array();

    // Destination ID
    if (isset($params['r'])){
        $dataRequest['r'] = $params['r'];
        $dataRequestAppend[] = '/(r)/'.rawurlencode(base64_encode($params['r']));
    }

    // User ID
    if (isset($params['u']) && is_numeric($params['u'])){
        $dataRequest['u'] = $params['u'];
        $dataRequestAppend[] = '/(u)/'.rawurlencode($params['u']);
    }

    // Username
    if (isset($params['l'])){
        $dataRequest['l'] = $params['l'];
        $dataRequestAppend[] = '/(l)/'.rawurlencode($params['l']);
    }

    if (!isset($params['l']) && !isset($params['u'])) {
        throw new Exception('Username or User ID has to be provided');
    }

    // Expire time for link
    if (isset($params['t'])){
        $dataRequest['t'] = $params['t'];
        $dataRequestAppend[] = '/(t)/'.rawurlencode($params['t']);
    }

    $hashValidation = sha1($params['secret_hash'].sha1($params['secret_hash'].implode(',', $dataRequest)));

    return "index.php/user/autologin/{$hashValidation}".implode('', $dataRequestAppend);
}
?>
```

### Custom Auto Logins

This section allows you to generate a persistent auto-login link. It's a less secure method than the first one but can be used if you are working on a local network without internet access.

![](/img/user/custom-auto-login.jpg)

## REST API

You can also generate an auto-login link using the [REST API](development/rest-api.md).

> https://api.livehelperchat.com/#/user/post_restapi_generateautologin

## Permissions

Required permissions:

> 'lhuser','userautologin'
