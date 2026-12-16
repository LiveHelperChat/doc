---
id: password-requirements
title: Password requirements
---

## Introduction

You can enforce password requirements for users to enhance security.

![](/img/user/password-requirements.jpg)

Configure them in:

> System configuration > Users > Password requirements (`user/passwordrequirements`)

## Settings

### Account

* **User has to change password every n days** — the user is asked to set a new password after this many days. Empty or `0` means passwords never expire.
* **Disable user automatically if from last login passed X number of days** — disables accounts that have not logged in for this many days. Needs the cron job below.
* **Force user logout if last login was X hours ago** — logs the user out this many hours after their last login. Needs the cron job below.
* **Maximum number of failed logins before account is disabled** — disables the account after this many failed logins in a row. The account stays disabled until an administrator enables it again, so anyone who knows a username can lock that operator out. We recommend [failed login throttling by IP](#failed-login-throttling-by-ip) instead and leaving this at `0`.
* **We should generate password for password reminder** — when the user opens the password reminder link, a new password is generated and shown to them, instead of letting them choose one.

### Failed login throttling by IP

Available since version 5.07.

Blocks password logins and password reset requests from an IP address for a while after too many failed logins, or too many password reset requests, from it. The account itself is never disabled.

* **Failed logins or password reset requests from one IP before it is blocked** — empty or `0` turns throttling off. We recommend `10`.
* **Count failed logins in the last X minutes** — default `15`.
* **Block the IP for X minutes** — default `15`.
* **Never throttle these IP addresses** — for example an office network where many operators share one public IP.

See [Failed login throttling by IP](../security.md#failed-login-throttling-by-ip) for how it works, which logins it covers and what is shown in the login history.

### Login restrictions

* **Allow to login only from these IP** — only these IP addresses or ranges can log in. Supported formats: `1.2.3.*`, `1.2.3/24` or `1.2.3.4/255.255.255.0`, `1.2.3.0-1.2.3.255`.
* **To these users id's login IP restrictions does not apply** — user IDs, separated by commas, that can log in from any IP.

### Password format requirements

* **Minimal password length** — we recommend at least `8`.
* **Uppercase letters required**, **Lowercase characters required**, **Numbers required**, **Special characters required** — the minimum number of each character type in a new password.

## Login monitoring cron job

To enable the automatic workflows of "Disable user automatically if X days have passed since the last login" and "Force user logout if the last login was X hours ago," set up a login monitoring cron job.

This job should be run every hour:

```shell script
php cron.php -s site_admin -c cron/login_monitoring
```

## Permissions

The following permissions are required:

`lhuser`, `pswdsecurity`
