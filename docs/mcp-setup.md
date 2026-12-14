---
id: mcp-setup
title: AI MCP Server and AI Help
sidebar_label: AI MCP Server
---

Live Helper Chat can expose its back office as a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. Any MCP capable client - ChatGPT, Claude, GitHub Copilot or your own agent - can then ask questions about your Live Helper Chat installation, such as:

* *"Which user ID belongs to `support@example.com`?"*
* *"What permissions does user 5 have?"*
* *"Why can user 5 not open chat 1234?"*
* *"Would chat 1234 be auto assigned, and if not, why?"*

The same tools also power **AI Help**, a built-in assistant in the back office. AI Help runs the tools inside Live Helper Chat and sends the question and tool results to an AI provider you choose (OpenAI, OpenRouter, Claude AI or a local OpenAI-compatible server).

:::note
This page is about Live Helper Chat acting as an MCP **server** - it exposes read only tools to an AI agent that runs elsewhere. To build an AI agent inside Live Helper Chat itself, where Live Helper Chat is the harness that drives the agent, see *How to use a bot (AI agent builder)*.
:::

The tools are **read only**. They inspect configuration and evaluate the same conditions the back office applies, but never change anything.

## Requirements

* PHP 8.2 or newer with the `composer` dependencies installed:

  ```shell
  cd lhc_web
  composer require mcp/sdk symfony/finder
  composer dump-autoload -o
  ```

  `composer.json` ships with `mcp/sdk` and `symfony/finder`, so a normal `composer install` is usually enough. The classmap is authoritative, so **always run `composer dump-autoload -o` after upgrading** - otherwise the tool classes are not discovered and the endpoint answers `503`.

## Enabling in settings.ini.php

Everything is **disabled by default**. The external MCP endpoint and AI Help are switched on independently in `settings/settings.ini.php`, in an `ai` section under `settings`:

```php
'ai' => array(
    'mcp' => false,            // External MCP endpoint (aimcp/mcp)
    'ai_help' => false,        // Built-in AI Help assistant
    'run_select' => false,     // Read-only database tools in AI Help (requires 'ai_help')
    'run_select_mcp' => false, // Read-only database tools on the external MCP endpoint (requires 'mcp')
),
```

| Key | Enables | Accepted values |
|---|---|---|
| `mcp` | The external MCP endpoint `/aimcp/mcp` and the **External MCP Endpoint** section of the setup page. | `true`, `false`, or an IP / user ID allowlist (see below). |
| `ai_help` | AI Help (`/site_admin/aimcp/help`), the **Test AI connection** button and the **Built-in AI Help Assistant** section of the setup page. Independent of `mcp`. | `true`, `false`, or an IP / user ID allowlist. |
| `run_select` | The read-only [database tools](#read-only-database-tools) in AI Help. Only works when `ai_help` allows the request. | `true`, `false`, or an IP / user ID allowlist. |
| `run_select_mcp` | The read-only database tools on the external MCP endpoint. Only works when `mcp` allows the request. | `true` or `false` only. Anything other than `true` counts as disabled. |

### IP and user ID allowlists

Instead of `true`, `mcp`, `ai_help` and `run_select` accept a list. Access is allowed when the client IP **or** the logged-in operator's user ID matches:

```php
'ai_help' => true,                                   // everyone
'ai_help' => '127.0.0.1,192.168.1.0/24',             // IPs / CIDR ranges
'ai_help' => array(1, 2),                            // user IDs
'ai_help' => array(1, '127.0.0.1'),                  // user ID 1 or that IP
'run_select' => '1, user:7, 192.168.1.0/24',         // mixed, comma separated
'run_select' => array('ips' => array('10.0.0.10-10.0.0.20', '172.16.5.*'), 'user_ids' => array(3, 9)),
```

* IP entries can be single IPv4/IPv6 addresses, CIDR ranges (`192.168.1.0/24`, `2001:db8::/32`), netmasks, wildcards (`172.16.5.*`) or ranges (`10.0.0.10-10.0.0.20`).
* User IDs are positive integers, optionally written as `user:7`.
* Values that are neither (for example `'yes'`, `'true'` or `0`) are treated as **disabled**.
* Requests to the external MCP endpoint carry a token, not an operator session, so in practice only the **IP** part of an `mcp` allowlist matches there.
* The client IP comes from Live Helper Chat's IP detection. If Live Helper Chat runs behind a reverse proxy with proxy mode enabled, configure the trusted proxies as well. Otherwise a forwarded IP header can be spoofed to get past an IP allowlist.

## The setup page

Open **System configuration → AI MCP Server** (`/site_admin/aimcp/key`). The menu entry and the page require the `lhaimcp` → `use` permission, which has to be granted in the role setup.

The page has three sections. A section whose switch is off in `settings.ini.php` is shown greyed out with a notice explaining what to set. If your access is restricted by an allowlist, the notice also shows your IP and user ID. Saving only updates the sections that are enabled, so settings in a disabled section are kept as they are.

| Section | Enabled by |
|---|---|
| **External MCP Endpoint** | `ai.mcp` |
| **Built-in AI Help Assistant** | `ai.ai_help` |
| **Read-only Database Tools** | `ai.run_select` and/or `ai.run_select_mcp` |

## Enabling the external MCP endpoint

1. Set `'mcp' => true` (or an IP allowlist) in `settings.ini.php`.
2. Open the setup page and fill in the **External MCP Endpoint** section:

| Field | Description |
|---|---|
| **MCP server name** | Name reported to the client during the `initialize` handshake. Default is `Live Helper Chat`. |
| **MCP endpoint URL** | Read only. This **is** what you paste into the client - it already contains the access token as `?token=<token>`. |
| **Access token** | Shared secret carried by the URL. The endpoint is **disabled while the field is empty**. Use **Generate new token** to create a 64 character random token, then **Save**. |

Clearing the token disables the endpoint again (it answers `503 MCP endpoint is not configured`).

The page also lists every tool currently exposed by the endpoint, read directly from the tool definitions, so the list can never drift away from what the client sees. Database tools appear there, marked `run_select_mcp`, only when they are exposed on the endpoint.

## Connecting a client

The endpoint speaks **Streamable HTTP**. Authentication is part of the URL - the token is simply a query parameter, there is nothing else to configure in the client:

```text
https://<your-host>/aimcp/mcp?token=<token>
```

| Setting | Value |
|---|---|
| URL | `https://<your-host>/aimcp/mcp?token=<token>` (copy it from the **MCP endpoint URL** field) |
| Transport | Streamable HTTP |
| Authentication | None - the token travels in the URL |

For clients that cannot use query parameters, the same token is also accepted as an `Authorization: Bearer <token>` header. Both forms are checked, only one is needed.

### ChatGPT

**Settings → Connectors → Advanced → Developer mode → Add custom connector**, paste the **MCP endpoint URL** from the back office (it already includes the token) and leave authentication as *None*.

Watch the setup video:

https://youtu.be/PfcDh0JekIk

### Claude

**Settings → Connectors → Add custom connector**, then provide the same URL. No token field needs to be filled in.

Watch the setup video:

https://youtu.be/PfcDh0JekIk

### Manual check

```shell
curl -X POST "https://example.com/aimcp/mcp?token=<token>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## AI Help

AI Help is a chat-style assistant in the back office (`/site_admin/aimcp/help`, linked from **System configuration** and from the setup page). It answers questions about operator permissions, chat and email visibility, auto assignment and statistics by calling the same tools as the MCP endpoint, inside Live Helper Chat.

### Enabling AI Help

1. Set `'ai_help' => true` (or an IP / user ID allowlist) in `settings.ini.php`. The external MCP endpoint does not need to be enabled.
2. Open the setup page and fill in the **Built-in AI Help Assistant** section:

| Field | Description |
|---|---|
| **Enable built-in AI Help assistant** | Turns the assistant on. |
| **AI Provider** | `OpenAI`, `OpenRouter`, `Claude AI (Anthropic)` or `Local (OpenAI-compatible)`. |
| **API Endpoint** | `Responses API (/v1/responses)` or `Chat Completions API (/v1/chat/completions)`, where the provider supports both. Use the Responses API for GPT-5 / reasoning models with tools. |
| **Local server URL** | Only for the local provider. See [Local provider](#local-provider). |
| **Model** | Model name. If left empty, the provider default is used (for example `gpt-4o-mini` for OpenAI). |
| **Timeout** | Seconds to wait for the provider (10-180). |
| **Max tool steps** | How many tool-calling rounds the assistant may take per question (1-10). |
| **Provider API key** | Stored encrypted. Leave blank to keep the current key. Optional for the local provider. |

3. Use **Test AI connection** to check the provider settings before saving, then **Save**.
4. Grant operators the `lhaimcp` → `use_ai_help` permission.

### API key handling

* The API key is stored encrypted and is never shown again after saving.
* **Changing the provider, or the local server URL, clears the stored API key** unless you enter a new key at the same time. A key is never sent to a different provider or server than the one it was saved for.
* Use **Clear stored API key** to remove it explicitly.

### Local provider

`Local (OpenAI-compatible)` talks to any server that implements the OpenAI Chat Completions API, such as llama.cpp, Ollama or vLLM. The default URL is `http://127.0.0.1:8081`; `/v1/chat/completions` is appended automatically if omitted.

To prevent the setup page from being used to reach internal services, the URL must point to a loopback address (`127.0.0.1`, `localhost`, `::1`). To use another host, add it to `site.aimcp_allowed_local_hosts` in `settings.ini.php`:

```php
'site' => array(
    // ...
    'aimcp_allowed_local_hosts' => array('192.168.1.50'),
),
```

Link-local and cloud metadata addresses (`169.254.*`, `fe80:*`) are always rejected, even if allowlisted. URLs with embedded credentials and non-HTTP schemes are rejected as well, and redirects are not followed.

## Available tools

You will find the available tools listed in the MCP configuration window.

### Example prompts

* `Find the user ID for support@example.com and list what departments it can access.`
* `Why can user 12 not open chat 555?`
* `Does /site_admin/department/edit/3 require special permissions?`
* `Nobody picks up chats in department 4. Which settings prevent auto assignment?`
* `Would chat 9876 be auto assigned, and to whom?`

## Read-only database tools

For questions the specialised tools do not cover, three optional database tools let the AI query Live Helper Chat tables directly:

| Tool | Purpose |
|---|---|
| `list_tables` | Search table names and descriptions. |
| `get_table_schema` | Exact columns, types, status constants, foreign keys and relations for up to 5 tables, read from `doc/update_db/db.json`. |
| `run_select` | Read-only `SELECT`, `COUNT`, `SUM`, `AVG`, `MIN` or `MAX` query on one `lh_*` / `lhc_*` table, optionally joined to up to 5 others. |

`run_select` never accepts raw SQL. The AI describes the query in Live Helper Chat's filter format (`table`, `columns`, `filters`, `operation`, `field`, `group`, `sort`, `limit`, `offset`), and Live Helper Chat validates every table and column against the schema before building the query. For example:

```json
{
  "table": "lh_chat",
  "columns": ["dep_id", "COUNT(*) AS total"],
  "filters": {"filtergt": {"time": 1735689600}, "filter": {"status": 2}},
  "group": ["dep_id"],
  "sort": "total DESC"
}
```

Each query runs in a read-only transaction with a 10 second time limit and returns at most 200 rows (offset up to 10 000). Long cell values are truncated.

### Enabling the database tools

Three things must all be in place:

1. **settings.ini.php:**
   * `'run_select' => true` (or an allowlist) for AI Help, and/or
   * `'run_select_mcp' => true` for the external MCP endpoint.
2. **Setup page:** tick **Allow read-only database SELECT queries (run_select)** in the **Read-only Database Tools** section. The checkbox is greyed out until one of the two settings above allows it. When `run_select_mcp` is on, the section shows an **Also exposed on MCP endpoint** badge.
3. **AI Help only:** grant operators the `lhaimcp` → `run_select` permission. Operators without it simply don't get the database tools.

The two settings are independent: `run_select` alone gives AI Help the tools but not the MCP endpoint, and `run_select_mcp` alone does the opposite.

:::warning
With `run_select_mcp` enabled, **anyone holding the MCP token** can read any table that is not blocked (chats, messages, emails, visitor details, operator emails) across all departments. The `lhaimcp` → `run_select` permission and the `run_select` allowlist do not apply to token clients. In AI Help, an operator with the `run_select` permission can likewise read data from departments they are not assigned to. Only enable these for people who should have this level of read access.
:::

### What is always blocked

Some tables and columns can never be queried, whatever the settings:

* **Tables** holding credentials, sessions or secrets: system configuration, password reset hashes, operator sessions, "remember me" tokens and passkeys, MCP sessions, REST API keys, Microsoft OAuth tokens, bot REST API configuration and its response cache, push notification subscribers, chat accept tokens, incoming webhooks and the audit log.
* **Columns** whose name is, or contains, a credential, for example `password`, `token`, `secret`, `api_key`, `credential`, `session_id`, `hash`, `params`, `configuration`. Visitor cookie IDs (`vid`) and mailbox sync logs (`last_sync_log`) are blocked as well.

Blocked columns cannot be selected, filtered, grouped or sorted on, even under an alias or inside an aggregate, and are hidden from `get_table_schema`.

## Notes on privacy

The standard tools return identifiers, flags and generic labels (`Department #12`) only. User names, usernames, chat nicks, visitor e-mail addresses and message bodies are not returned - the only exception is `get_user_id_by_email`, where the address is the lookup key itself.

The [database tools](#read-only-database-tools) are different: `run_select` returns real row data, which can include visitor names, e-mail addresses, IP addresses and message text, except for the blocked columns.

With **AI Help**, the question and every tool result are sent to the configured AI provider. If chat or email data must not leave your infrastructure, use the local provider or keep the database tools disabled.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `403 AI MCP server is disabled in settings/settings.ini.php` | `ai.mcp` is `false`, missing, or your IP is not in its allowlist. |
| AI Help page says *AI Help is disabled in settings/settings.ini.php* | `ai.ai_help` is `false` or missing. AI Help no longer follows `ai.mcp` - set `'ai_help' => true`. |
| AI Help says access is restricted | Your IP / user ID is not in the `ai.ai_help` allowlist. The notice shows the IP and user ID that were checked. |
| AI Help menu link is missing | `ai.ai_help` does not allow you, or the operator lacks the `lhaimcp` → `use_ai_help` permission. |
| A section of the setup page is greyed out | Its switch (`ai.mcp` or `ai.ai_help`) is off for you in `settings.ini.php`. |
| *Allow read-only database SELECT queries* cannot be ticked | Neither `ai.run_select` nor `ai.run_select_mcp` allows it. |
| AI Help never uses the database tools | The checkbox is not ticked, `ai.run_select` does not allow you, or the operator lacks the `lhaimcp` → `run_select` permission. |
| MCP client does not see `run_select` | `ai.run_select_mcp` is not exactly `true`, or the checkbox is not ticked. Reconnect the client after changing it. |
| *Local server URL must be a valid loopback ... URL* | The local provider URL is not loopback and not listed in `site.aimcp_allowed_local_hosts`. |
| AI Help reports a missing API key after changing provider | Changing the provider or the local server URL clears the stored key. Enter the key again. |
| `503 MCP endpoint is not configured` | No token set in **AI MCP Server**. |
| `401 Unauthorized` | Wrong or missing token. |
| `503 The MCP server is not available` | The SDK is not installed or the autoloader is stale. Run `composer require mcp/sdk symfony/finder` and `composer dump-autoload -o`. |
| Tool missing in the client | A new tool class was added. Run `composer dump-autoload -o` and reconnect the client. |
| Client cannot reach the endpoint | Check that your web server forwards `Authorization` to PHP (some FastCGI setups strip it) and that no WAF blocks `POST` to the endpoint. |
