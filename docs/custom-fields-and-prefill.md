---
id: custom-fields-and-prefill
title: Pre-filling form fields and adding custom fields
sidebar_label: Custom fields
---

This feature is usefull if you are integrating third party system and want to prefill/pass some variables to Live Helper Chat. Later these variables can be used in Rest API calls etc...

## Defining fields which visitor can fill
The easiest way to do that is to define them in back office. It can be done in

 > "Settings" > "Live help configuration" > "Start chat form settings" > "Default settings" > "Custom fields"

* See video about custom fields defined in back office - https://youtu.be/huUlx55velk?t=88

* See video about custom fields passed programmatically - https://youtu.be/vEeQVGZgnds

## Passing custom variables

This is preferred way to pass attributes without exposing any UI for the visitor.

> System Configuration -> Additional chat variables

### Main chart variable definition

If you want to pass nick you have to define it first in variables.

[![](https://livehelperchat.com/var/media/images/customvars.png)](https://livehelperchat.com/var/media/images/customvars.png)

### Additional chat variable visible by operator

Fields for defining a custom chat variable that will be visible to the operator. This variable is a non-main chat variable.

![](/img/chat/additional-variable.png)

### Additional chat variable not visible by operator.

Fields while defining custom chat variable which will be NOT visbile by operator. This variable is non main chat variable.

![](/img/chat/chat-variable.png)

* `Department` if you do not choose department this field presence will be always checked. I suggest do not choose anything in this field.
* `Javascript/Cookie variable value` - I suggest always use `lhc_var.` prefix. Live Helper Chat monitors this variable for a changes and updates chats automatically. If you are using cookie name and variable is not passed try to change `.` to `_` in the variable name.
* `Variable name` - this field will be visible for an operator as additional variable name.
* `Variable identifier` - this is the key by which you can access this attribute from Rest API calls `{{lhc.var.<chat variable key>}}` or `{{lhc.add.<additional variable key/identifier>}}` or in bot responses `{lhc.add.<field identifier>}` or `{lhc.var.<variable key>}`
* `Log message for for variable. Variables you can use {old_val}, {new_val}` - if you enter a text operator will see a system message if variable is changed while chat is going.
* `If variable is not passed should we keep previously recorded value?` - if you want to keep previously passed value even if current page view does not have it. check it. Usefull for passing username if user logs out.
* `This variable is invisible for operator and will be stored in chat_variables attribute` - this variable will be stored in `chat_variables` attribute and later can be accessed through 
  * For bot response - `{{lhc.var.<chat variable key>}}` or in bot responses `{lhc.var.<variable key>}`
  * `chat_variable.<Variable identifier>` or `{args.chat.chat_variables_array.<Variable identifier>}` for additional chat column.
  * If you do *not* check this variable it should be accessed for additional chat columns
    * `additional_data.<Variable identifier>`
* `Variable type` - choose data type variable should be checked against (`String`, `Integer`, `Decimal`, `Encrypted`, `Website cookie`, `JWT Token content field`).
* `Try to decrypt variable first` - attempts to decrypt incoming values first and marks them as secure if decryption succeeds, otherwise falls back to the regular variable type.
* `Require authenticated encryption (AES-256-GCM v2 only, reject legacy AES-256-CBC)` - accepts only authenticated `v2:` (`AES-256-GCM`) tokens for this variable and rejects legacy `AES-256-CBC` values.
* `Require __varex expiration timestamp on encrypted variable` - rejects encrypted values that do not include a valid future `__varex<unix_timestamp>` expiration suffix.
* `Require variable identifier (key-value) binding for encrypted variable` - requires `v2:` tokens authenticated with AAD matching this variable's `Variable identifier` (e.g. `pid`, `lhc.nick`, `lhc.email`), preventing values from being swapped between variables.

Javascript part would look like.

```js
if (typeof lhc_var === 'undefined') { // This variable has to be defined before Live Helper Chat embed script.
    window.lhc_var = {}; // Window is required to define variable in global scope 
};  
lhc_var.usernamepassing = 'giovanninew2';
```

This variable can be chagned on the fly and it will be updated automatically.

[![](https://livehelperchat.com/var/media/images/gender.png)](https://livehelperchat.com/var/media/images/gender.png)And if you want to pass any other additional variable. Just define it as above :)

```js

if (typeof lhc_var === 'undefined') { // This variable has to be defined before Live Helper Chat embed script.
    window.lhc_var = {}; // Window is required to define variable in global scope 
};
lhc_var.gender = 'Gender';
```

For static URL you can prefill those by `?jsvar[7]=customvar` structure is as `jsvar[<additional chat variable id>]=<value>`

You can update any core attribute of chat object. Like `lhc.email`,`lhc.phone` etc. All possible attributes you can find [https://api.livehelperchat.com](https://api.livehelperchat.com) at the bottom under `Models > Chat`

## Passing monitor variable via postMessage 

* In this scenario we are passing `login` and `token` variables defined in back office.
* `action: 'lhc_set_var'` is a required part for it work.

```
window.postMessage({action: 'lhc_set_var', login: 'my_login', token: 'my_token'},'*');
```

## Passing monitored variable directly as argument

```javascript
LHC_API = LHC_API||{};
LHC_API.args = {lhc_var : {gender: 'Male'}, mode:'widget',lhc_base_url:'//demo.livehelperchat.com/',wheight:450,wwidth:350,pheight:520,pwidth:500,leaveamessage:true,department:[1],check_messages: true};
//... Rest of the script
```

Now you can change variable value on the fly by doing something like this

```javascript
LHC_API.args.lhc_var.gender = 'Male seller'
```

Most common mistake is just pass your variable and later modify it expecting it will be monitored.

```javascript
var myVariable = {"gender":"Male"};
LHC_API.args = {lhc_var : myVariable,// ... rest of arguments

// Somewhere in async call of your app
// myVariable.gender = "Male seller"; This will NOT work. You have to do something like this instead
LHC_API.args = {lhc_var : myVariable, loadcb : function(){ myVariable = LHC_API.args.lhc_var; },//...

// Now you can just modify anywhere you want. `myVariable` should be type of `Proxy`
myVariable.gender = "Male seller";
```

## Showing custom column in chat list

It's possible in dashboard window to show custom column. This can be done by navigating to

> System Configuration -> Additional chat columns

You can set these values as `Variable name`

 * `lhc.<variable>` - you can find possible attributes definition in [https://api.livehelperchat.com](https://api.livehelperchat.com) under Models section. E.g lhc.nick
 * `additional_data.<custom_variable_passed>` - E.g `additional_data.gender`
 * `chat_variable.<extension_variable>` - E.g `chat_variable.pid` to show data from `chat.chat_variables_array`. This would be invisible variable if you choose from `Chat Variables` options.
 * `{args.chat.<any_var>.<any_var>}` - you can go as deep as you want.
 * `{args.chat.chat_variables_array.playerClass}||{args.chat.mail_variables_array.player.playerClass}` - will pickup which one founds first. Either `{args.chat.chat_variables_array.playerClass}` or `{args.chat.mail_variables_array.player.playerClass}`

### How to show variable in chat window

Just check `Enabled in chat window`. At the bottom you will see variable Name and it's value.

### Example how to define chat column from main chat attributes

![](/img/chat/chat-nick.jpg)

Example how it would look like

![](/img/chat/chat-column-custom.jpg)

### Example how to define chat column from additional chat variables

![](/img/chat/additional-chat-column.png)

### Example how to define custom icon within chat

![](/img/bot/sentiment-per-message/sentiment-icon-chat.png)

## Prefilling and defining custom variables

This feature allows to prefill various variables including the ones defined in back office start chat form settings. If you want to prefill `Department` refer to [Javascript arguments](javascript-arguments.md) article.

```js
<script type="text/javascript">
// This variable has to be defined before Live Helper Chat embed script.
var LHCChatOptions = {};  

// Custom variables definition directly in JS
LHCChatOptions.attr = new Array();  
LHCChatOptions.attr.push({'name':'Bet ID','value':'bet_id','type':'text','size':6,'req':true});  
LHCChatOptions.attr.push({'name':'Transaction ID','value':'','type':'text','size':6});  
LHCChatOptions.attr.push({'name':'Bet ID 2','value':'bet_id 2','type':'hidden','size':0});  
LHCChatOptions.attr.push({'name':'Transaction ID 2','value':'','type':'text','size':12,'show':'on'});  

/* 
 * You can also pass encrypted variables
 * <?php echo base64_encode(lhSecurity::encrypt('<data_to_encrypt>,'<secret_key>','<secret_data_key>'))?>
*/
LHCChatOptions.attr.push({'name':'EncryptedTwo','value':'sb29scUd/KH2O778oMAGLGqqi7Q9oNflysbpx4X6Dp8=','type':'hidden','size':0,'encrypted':true});


// For default fields being prefilled/collected they have to be enabled in start chat form settings page.

// Prefill default fields. If you prefill fields this way even if they have checked `Hide if prefilled`
// They will not be hidden.
LHCChatOptions.attr_prefill = new Array();  
LHCChatOptions.attr_prefill.push({'name':'email','value':'remdex@gmail.com','hidden':true});  
LHCChatOptions.attr_prefill.push({'name':'phone','value':'370454654'});  
LHCChatOptions.attr_prefill.push({'name':'username','value':'Username here'});  
LHCChatOptions.attr_prefill.push({'name':'question','value':'Default user message'}); 

// It's the easiest way to prefill all fields including the ones you defined in back office.
// index value can be field identifier
// 'name_surname' this time is custom admin field defined in back office.
// 'dropdopwn' this time is custom admin field defined in back office and is dropdown.
// If field has checked `Hide if prefilled` it will be hidden.
LHCChatOptions.attr_prefill_admin = new Array();
LHCChatOptions.attr_prefill_admin.push({'index':'name_surname','value':'remdex@gmail.com'});
LHCChatOptions.attr_prefill_admin.push({'index':'question','value':'remdex@gmail.com'});
LHCChatOptions.attr_prefill_admin.push({'index':'email','value':'remdex2@gmail.com'});
LHCChatOptions.attr_prefill_admin.push({'index':'username','value':'remdex2@gmail.com'});
LHCChatOptions.attr_prefill_admin.push({'index':'phone','value':'rem'});
LHCChatOptions.attr_prefill_admin.push({'index':'dropdopwn','value':'Siauliai'});

</script>
```
![](/img/chat/prefill-admin-field.png)

This future is usefull then user is logged and you want to pass let say logged user id etc. Some additional attributes and their value. Currently additional attributes can be two types

* text - is visible to user
* hidden - hidden is passed as invisible field from user point of view
* req - field is required
* show - (on - show this field only for online form, off - show this field only for offline form), if skipped for online and offline form field will be shown.

### Restricting which variables visitors can pass

:::caution
`LHCChatOptions.attr` runs in the visitor's browser, so a visitor can add their own attributes (from the browser console or by calling the API directly). For this reason passing these attributes is **disabled by default** and has to be enabled explicitly. Never trust unencrypted `attr` values for authorization or identity.
:::

How each prefill option is limited:

| Option | Accepts any name? |
|---|---|
| `LHCChatOptions.attr` | Disabled by default. When enabled, any name or only the listed ones (see below) |
| `LHCChatOptions.attr_prefill` | No. Only built-in fields enabled in start chat form settings |
| `LHCChatOptions.attr_prefill_admin` | No. Only custom fields defined in start chat form settings |
| Chat variables (`jsvar`) | No. Only variables defined in `Additional chat variables` |

To use `LHCChatOptions.attr`, open **Start chat form settings -> Additional form settings -> Custom JS attributes**:

* **Enable custom variables passing (LHCChatOptions.attr)** unchecked (default) - all attributes passed by `LHCChatOptions.attr` are ignored.
* Checked and **Allowed attribute names** is empty - any attribute name and value sent by the visitor is accepted and saved with the chat.
* Checked and the list is not empty - only listed attributes are accepted. Enter one attribute `name` per line (case insensitive), e.g. `Bet ID`.

Attributes that are not accepted are dropped silently, and their `req` flag is ignored. The setting is respected for both the online and offline forms, the start chat REST API, department-specific start chat settings, and the online visitor profile (attributes passed by `LHCChatOptions.attr` or the `onattr` argument are not saved to the online visitor either). Authenticated REST API calls updating an online visitor are not restricted.

:::note
If you upgrade from a version without this option and use `LHCChatOptions.attr`, enable it in the default start chat form settings and in every department-specific start chat settings you have, otherwise these attributes will no longer be saved.
:::

If you only need back office defined fields, the simplest option is to not use `LHCChatOptions.attr` at all. Use `attr_prefill_admin` for start chat form fields and [Additional chat variables](#how-to-pass-variable-defined-in-back-office-start-chat-form-settings-as-a-custom-field) for background data. For values the visitor must not change, use [encrypted attributes](#how-securely-pass-attributes).

### How to pass variable defined in back office start chat form settings as a custom field?

While defining variable in `Custom fields` section of start chat form settings. Remember `Field identifier`. Let say in our scenario it's named `player_name`

Now in `Automation -> Additional chat variables` put `Variable identifier` as `player_name`. As long they matches we will prefill and pass that variable.

## How securely pass attributes?

You can securely pass attributes so visitors cannot read or forge their values (useful for passing user ID, login, email, VIP tier, etc.).

### 1. Configure encryption key and chat variables

1. Navigate to **Start chat form settings -> Default settings -> Additional form settings** (e.g. `https://demo.livehelperchat.com/site_admin/chat/startchatformsettings#/panel3`).
2. Enter an **Encryption key** (at least 40 characters long).
   * If you use department-specific start chat settings and leave their encryption key empty, Live Helper Chat falls back to the default encryption key.
   * If no encryption key is configured at all, decryption fails closed — plaintext values are never accepted as encrypted.
3. Define your variables under **System Configuration -> Additional chat variables** with `Variable type` set to **`Encrypted`** (or check `Try to decrypt variable first`).
4. Optionally enable per-variable security rules on each variable:
   * **`Require authenticated encryption (AES-256-GCM v2 only, reject legacy AES-256-CBC)`** — prevents CBC IV bit-flipping tampering by rejecting legacy `AES-256-CBC` tokens.
   * **`Require __varex expiration timestamp on encrypted variable`** — prevents indefinite token replay by requiring a valid future `__varex<unix_timestamp>` suffix.
   * **`Require variable identifier (key-value) binding for encrypted variable`** — binds each ciphertext to its `Variable identifier` (via GCM AAD) so an encrypted value from one variable (e.g. `skin_id`) cannot be pasted into another variable (e.g. `pid`).

### 2. Encrypt values on your website backend

Download/copy the helper class from [lhsecurity.php](https://github.com/LiveHelperChat/livehelperchat/blob/master/lhc_web/doc/autologin/lhsecurity.php).

#### Recommended format: Authenticated `AES-256-GCM` (`v2:`)

`lhSecurity::encrypt($data, $key, $aad = '')` produces an authenticated `v2:` token:

* **Wire format:** `"v2:" . base64_encode(iv[12] . tag[16] . ciphertext)`
* **Cipher:** `aes-256-gcm` with a random 12-byte IV and 16-byte authentication tag
* **Key derivation:** `hash('sha256', $key, true)` (32 raw bytes, so all characters of keys ≥ 40 chars contribute entropy)
* **Additional Authenticated Data (AAD):** optional `$aad` string matching the variable's `Variable identifier` (e.g. `playerClass`, `lhc.nick`, `lhc.email`, `pid`)

```php
// 1. Authenticated AES-256-GCM (v2)
lhSecurity::encrypt('<data_to_encrypt>', '<secret_key>');

// 2. With expiration timestamp (__varex)
lhSecurity::encrypt('<data_to_encrypt>__varex' . (time() + 600), '<secret_key>');

// 3. With expiration timestamp + variable identifier (key-value) binding (recommended)
lhSecurity::encrypt('<data_to_encrypt>__varex' . (time() + 600), '<secret_key>', '<variable_identifier>');
```

#### Embed example (modern widget)

```html
<?php
$encryptionKey = '<your_secret_key>'; // min 40 characters
$expiresAt = time() + 600; // valid for 10 minutes
?>
<script>
    var LHC_API = LHC_API || {};

    if (typeof lhc_var === 'undefined') {
        var lhc_var = {};
    }

    // Authenticated AES-256-GCM (v2) with __varex expiration and key-value binding
    lhc_var.playerClass = '<?php echo lhSecurity::encrypt("new_player__varex" . $expiresAt, $encryptionKey, "playerClass")?>';
    lhc_var.login = '<?php echo lhSecurity::encrypt("remdex_encrypted__varex" . $expiresAt, $encryptionKey, "lhc.nick")?>';
    lhc_var.email = '<?php echo lhSecurity::encrypt("user@example.com__varex" . $expiresAt, $encryptionKey, "lhc.email")?>';

    // Legacy AES-256-CBC (supported when "Require authenticated encryption" and "Require key-value binding" are unchecked)
    // lhc_var.login = '<?php echo lhSecurity::encryptLegacy("remdex_encrypted", $encryptionKey)?>';

    LHC_API.args = {
        mode: 'widget',
        lhc_base_url: '//example.com/index.php/',
        wheight: 450,
        wwidth: 350,
        pheight: 520,
        pwidth: 500,
        leaveamessage: true,
        check_messages: true
    };

    (function() {
        var po = document.createElement('script'); po.type = 'text/javascript'; po.setAttribute('crossorigin', 'anonymous'); po.async = true;
        var date = new Date();
        po.src = '//example.com/design/defaulttheme/js/widgetv2/index.js?' + ("" + date.getFullYear() + date.getMonth() + date.getDate());
        var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(po, s);
    })();
</script>
```

#### Backwards compatibility & migrating from legacy `AES-256-CBC`

Existing integrations using legacy `AES-256-CBC` (`base64(iv[16] . ciphertext)` / `lhSecurity::encryptLegacy()`) continue to work by default as long as `Require authenticated encryption` and `Require variable identifier (key-value) binding` remain unchecked on a variable.

Recommended zero-downtime migration per variable:
1. Leave the three strict checkboxes unchecked on the variable while your website still sends legacy `AES-256-CBC` values.
2. Update your website backend to encrypt that variable with `lhSecurity::encrypt($val . '__varex' . (time() + 600), $key, $varIdentifier)`.
   * Note: Even before `Require variable identifier (key-value) binding` is checked, `v2:` tokens encrypted with `$aad` already reject cross-variable swapping while still accepting unbound `v2:` tokens.
3. Once verified, check **`Require authenticated encryption`**, **`Require __varex expiration timestamp`**, and **`Require variable identifier (key-value) binding`** on that variable.

#### Testing encryption in back office

In **Start chat form settings -> Additional form settings -> Encryption**, you can use the **Test encrypt/decrypt** tool to test both `AES-256-GCM (v2)` and `Legacy AES-256-CBC`, optional `Variable identifier` (key binding), `TTL sec (__varex)`, and the three enforcement toggles before enabling them on your variables.

#### Forcing encrypted mode from embed code

If your variables can be passed both insecurely and securely across different sites, you can force encrypted handling in your embed code:

```js
<script>
var LHC_API = LHC_API || {};
LHC_API.args = {
    vars_encrypted: true // Variables will be treated as encrypted even if their back-office type is not set to Encrypted.
    // ...
};
</script>
```

### What happens if decrypt fails or expires?

* For **Additional chat variables** (`Variable type = Encrypted`): failed or expired values are ignored — they are not saved as error strings, do not overwrite previously verified values on an active chat, and never receive the `*_secure: true` / encrypted lock badge.
* If a visitor omits an encrypted `lhc.nick` or `lhc.email` and fills the form manually, the chat stores the form input **without** the `enhanced_encryption` lock icon (`nick_secure` / `email_secure` is not set).
* For legacy `attr` / `attr_prefill_admin` fields, decryption errors are returned as validation errors or recorded on the field without the `secure` flag.

## How to update attributes while user already is having a chat?

### New widget
You just have to change value of javascript variable.
```js
if (typeof lhc_var === 'undefined'){
    window.lhc_var = {};  // Window is required to define variable in global scope 
};
lhc_var.gender = 'Gender Update';
```

 > :information_source: If you are passing encrypted variables with a department, department-specific start chat form settings use their own encryption key when set, or fall back to the default start chat form settings encryption key if left empty.


### Old widget
There is two ways to update them

1.  Either update attributes by changing prefilled attribute values. Only hidden fields values are updated. After you have updated any of these
    1.  LHCChatOptions.attr_prefill.push || LHCChatOptions.attr_prefill_admin || LHCChatOptions.attr
    2.  Just call lh_inst.refreshCustomFields();
2.  ​Another way is just call function with arguments. In this example we pass order_id as regular field and Transaction ID as encrypted key
    1.  lh_inst.updateAttribute({"order_id":{"val":454},"Transaction ID":{"val":"<?php echo base64_encode(lhSecurity::encrypt('data_to_encrypt','_<secret_key>_','_<secret_data_key>'_'))?>","enc":true}});_

After these actions operator back office chat window will update an chat data will be shown on right column in main cha tinformation tab.

## Prefilling variables by URL

It's also possible to prefill variables directly by URL. Usefull in case you want to open popup directly to the chat start form.

For options to generate main attribute 

E.g

`https://demo.livehelperchat.com/chat/start<arguments>`

Main attributes options

```
/(id)/<chat id> - chat id to use
/(hash)/<chat hash> - chat hash
/(department)/<department 1/department 2> -> department to use E.g /(department)/1/2
/(theme)/<theme_id> -> theme to use 
/(mobile)/<true|false> -> is it mobile device or not
/(vid)/ -> visitiro unique hash.
/(identifier)/<identifier hash>'
/(inv)/<invitation_id>' - invitation to use
/(survey)/<survey_id> - survey id to use
/(priority)/<priority> - priority to set
/(operator)/<operator_id> - operator to set for pending chat
/(bot)/<bot_id> - bot to use
/(mode)/<popup/embed> - default mode if popup. If you are planning to use it as iframe source set it to embed. This is only usefull if you want to have multiple chat's in the same page.
?jsvar[<additional chat variable ID>]=customvar - prefill additional chat variable defined in `Additional chat variables` section. 7 is additional chat variable ID
?value_items_admin[<index_back_office_field>]=customvar - These field you define in back office `Start chat form settings` => `Custom fields`
```

To know how URL would look like with prefilled E-mail, Phone. You can just generate embed code prefill variables with Javascript and click popup window. So in popup URL you would see how URL should look like.

E.g

`http://demo.livehelperchat.com/chat/start?prefill%5Bemail%5D=remdex%40gmail.com&prefill%5Bphone%5D=370454654&prefill%5Busername%5D=Username%20here&value_items_admin[0]=back_office_field&jsvar[7]=customvar`

## Prefilling variables on old widget

If you want to change default form start fields you can do that at "Configuration" => "Live help configuration" => "Start chat form settings".

If standard fields is not enough and you want to have custom fields in start chat form or prefill some attributes by default.

Example of script for page embed additional attributes (form visible page itself):

```html
<!-- Place this tag where you want the Live Helper Plugin to render. -->  
<div id="lhc_status_container_page"></div>
```

```js
<script type="text/javascript">  
 var LHCChatOptionsPage = {};  
 LHCChatOptionsPage.opt = {};
 
 LHCChatOptionsPage.attr = new Array();  
 LHCChatOptionsPage.attr.push({'name':'Bet ID','value':'bet_id','type':'text','size':6,'show':'on'});  
 LHCChatOptionsPage.attr.push({'name':'Transaction ID','value':'','type':'text','size':6});  
 LHCChatOptionsPage.attr.push({'name':'Bet ID 2','value':'bet_id 2','type':'hidden','size':0});  
 LHCChatOptionsPage.attr.push({'name':'Transaction ID 2','value':'','type':'text','size':12,'show':'on'});  
 LHCChatOptionsPage.attr_prefill = new Array();  
 LHCChatOptionsPage.attr_prefill.push({'name':'email','value':'remdex@gmail.com','hidden':true});  
 LHCChatOptionsPage.attr_prefill.push({'name':'phone','value':'370454654'});  
 LHCChatOptionsPage.attr_prefill.push({'name':'username','value':'Username here'});  
   
 // Prefill fields which were generated from back office  
 LHCChatOptionsPage.attr_prefill_admin = new Array();  
 LHCChatOptionsPage.attr_prefill_admin.push({'index':'0','value':'remdex@gmail.com'});  
 LHCChatOptionsPage.attr_prefill_admin.push({'index':'1','value':'remdex@gmail.com'});
 
 (function() {  
 var po = document.createElement('script'); po.type = 'text/javascript'; po.async = true;  
 po.src = 'http://demo.livehelperchat.com/index.php/chat/getstatusembed/(leaveamessage)/true';  
 var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(po, s);  
 })();  
 </script>
```

Example of script for page widget script (first is shown status widget and form is opened in external page or widget):

```js
 <script type="text/javascript">  
 var LHCChatOptions = {};  
 LHCChatOptions.attr = new Array();  
 LHCChatOptions.attr.push({'name':'Bet ID','value':'bet_id','type':'text','size':6,'req':true});  
 LHCChatOptions.attr.push({'name':'Transaction ID','value':'','type':'text','size':6});  
 LHCChatOptions.attr.push({'name':'Bet ID 2','value':'bet_id 2','type':'hidden','size':0});  
 LHCChatOptions.attr.push({'name':'Transaction ID 2','value':'','type':'text','size':12,'show':'on'});  
 LHCChatOptions.attr_prefill = new Array();  
 LHCChatOptions.attr_prefill.push({'name':'email','value':'remdex@gmail.com','hidden':true});  
 LHCChatOptions.attr_prefill.push({'name':'phone','value':'370454654'});  
 LHCChatOptions.attr_prefill.push({'name':'username','value':'Username here'});  
 LHCChatOptions.attr_prefill.push({'name':'question','value':'Default user message'}); 
   
// Prefill fields which were generated from back office `Start a chat form settings` => `Custom fields`
 LHCChatOptions.attr_prefill_admin = new Array();
 LHCChatOptions.attr_prefill_admin.push({'index':'0','value':'remdex@gmail.com'});
 LHCChatOptions.attr_prefill_admin.push({'index':'1','value':'remdex@gmail.com'});
   
 LHCChatOptions.opt = {widget_width:320};
 
 (function() {  
 var po = document.createElement('script'); po.type = 'text/javascript'; po.async = true;  
 po.src = 'http://demo.livehelperchat.com/index.php/chat/getstatus/(click)/internal/(position)/middle_right/(leaveamessage)/true/(check_operator_messages)/true/';  
 var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(po, s);  
 })();  
 </script>
```

Pay attention that **LHCChatOptions** and **LHCChatOptionsPage** is different variables.

You can also prefill form directly by URL. E.g  
http://demo.livehelperchat.com/chat/startchat/(leaveamessage)/true?prefill%5Bemail%5D=remdex%40gmail.com&prefill%5Bphone%5D=370454654&prefill%5Busername%5D=Username%20here&value_items_admin[0]=back_office_field

## How prefill just message field using js call? [Old widget]

```html
<input type="button" value="Test workflow" onclick='lh_inst.setDefaultMessage(<?php echo json_encode('Product #fdfdf')?>);lh_inst.lh_openchatWindow()'></input>
```

## Permissions

Required permission to configure `Additional chat variables`

> 'lhchat','administratechatvariable'

Required permission to configure `Additional chat columns`

> 'lhchat','administratecolumn'
 
## How to pass registered visitor username as a nick?

This is the common flow to show logged visitor username in the chat application. Instead of a `Visitor` you will see his real nick.

 * We have to define `System configuration -> Live help configuration -> Additiona chat variables`

Username definition looks like.

![](/img/chat/additional-chat-username.png)

 * `Javascript/Cookie variable value` - `lhc_var.usernamepassing`
 * `Variable name` - `Login`
 * `Variable identifier` - `lhc.nick`
 * `Log message for for variable. Variables you can use {old_val}, {new_val}` - just for log in the chat. It's optional.
 * `Variable type` - `String (case insensitive)`

Modify embedded JS

```js
if (typeof lhc_var === 'undefined') { // This variable has to be defined before Live Helper Chat embed script.
    window.lhc_var = {}; // Window is required to define variable in global scope 
};  
lhc_var.usernamepassing = 'remdex'; // PHP generated or just some plain JS var
```

How to map same logged visitor online session across multiple devices. More information you can find at [javascript arguments](javascript-arguments.md)

```js
if (typeof lhc_var === 'undefined') { // This variable has to be defined before Live Helper Chat embed script.
    window.lhc_var = {}; // Window is required to define variable in global scope 
};  
lhc_var.usernamepassing = 'remdex'; // PHP generated or just some plain JS var

var LHC_API = LHC_API || {};
LHC_API.args = {
    UUID : '<?php echo md5($user_id + "some hash")?>'; // PHP generated or just some plain JS var
    mode: 'widget',
    lhc_base_url: '//chatgpt.livehelperchat.com/index.php/',
    wheight: 450,
    wwidth: 350,
    pheight: 520,
    pwidth: 500,
    leaveamessage: true,
    department: ["1"],
    check_messages: false
};
(function() {
    var po = document.createElement('script');
    po.type = 'text/javascript';
    po.setAttribute('crossorigin', 'anonymous');
    po.async = true;
    var date = new Date();
    po.src = '//chatgpt.livehelperchat.com/design/defaulttheme/js/widgetv2/index.js?' + ("" + date.getFullYear() + date.getMonth() + date.getDate());
    var s = document.getElementsByTagName('script')[0];
    s.parentNode.insertBefore(po, s);
}
)();
```
