---
id: auto-login
title: How to Use the Auto Login Module
sidebar_label: Auto login
---

First, take a look at the GitHub repository for [autologin.php](https://github.com/LiveHelperChat/livehelperchat/blob/master/lhc_web/doc/autologin/autologin.php).

The Auto Login module in LHC can be found at "Configuration" => "System" => "Auto login settings".

1.  In this window, you have to configure two settings after installation:
    1.  Enable the module.
    2.  Change the secret hash. Enter a random text with a minimum length of 32 characters. Shorter secrets (10 characters or more) saved in older versions keep working.

These are all the changes that need to be made within LHC itself. Now, we can proceed to generate the auto-login link. The `autologin.php` file accepts several parameters:

```php
<?php echo generateAutoLoginLink(array('r' => 'chat/chattabs', 'u' => 1, /* 'l' => 'admin', */ 't' => 60, 'secret_hash' => 'YOUR_SECRET_HASH'))?>
```

*   `r` - Represents the URL. It should be the module URL without the `site_admin` prefix. For example: `chat/single/5993`.
*   `u` - Represents the User ID that the user should be logged in as. You can find the User ID in the users list.
*   `l` - Represents the user login/username. It's optional. You have to pass either `u` or `l`, but NOT both at the same time. If the username contains a comma, use `u` instead.
*   `t` - Represents how long the auto-login link should be valid, in seconds from its generation. In the example above, the link is valid for 60 seconds. If omitted, the link is valid for 300 seconds. The maximum is 3600 seconds. Pass the number of seconds, not a Unix timestamp. Links without an expiry time are not accepted. A link can be used more than once until it expires, so keep this value short.
*   `secret_hash` - This is the secret hash from the LHC back office. It's the random string you entered previously.

That's all there is to it! The `generateAutoLoginLink` function in the `autologin.php` file will return the link, excluding the base LHC installation path. For example, if you have installed the chat in a subdirectory, the link should look like this (logging in a user based on User ID, valid for 60 seconds):

```html
<a target="_blank" href="http://example.com/chat/<?php echo generateAutoLoginLink(array('r' => 'chat/chattabs', 'u' => 1, 't' => 60, 'secret_hash' => 'YOUR_SECRET_HASH'))?>">Login me</a>
```

If the chat is installed as a subdomain, the link generation code could look like this (logging in a user based on username, valid for 60 seconds):

```html
<a target="_blank" href="http://support.example.com/<?php echo generateAutoLoginLink(array('r' => 'chat/chattabs', 'l' => 'admin', 't' => 60, 'secret_hash' => 'YOUR_SECRET_HASH'))?>">Login me</a>
```

The function in `autologin.php` works with LHC versions newer than 4.85v. For older versions, see [LHC 4.85v and older](../users/auto-login.md#lhc-485v-and-older).
