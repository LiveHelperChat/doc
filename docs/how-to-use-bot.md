---
id: how-to-use-bot
title: How to use a bot (AI agent builder)
---

Live Helper Chat is a visual **AI agent builder** with a bot interface. You build an agent from triggers, events and actions, and the LHC bot engine acts as the **harness** that runs it and talks to the AI service of your choice.

## AI agents, harness and bots - terminology

Throughout this documentation the following terms are used:

| Term | Meaning |
| --- | --- |
| **AI agent** | The component that decides what happens next: a model (LLM) combined with instructions, tools and conversation state. |
| **Harness** | The runtime that drives the agent. It receives events, keeps conversation state, calls the model, executes the returned actions/tool calls and delivers replies to the visitor. In Live Helper Chat the bot engine is the harness. |
| **Bot** | The Live Helper Chat side definition and interface of an agent: trigger groups, events, actions and the visual builder. Creating a bot means defining the agent the harness runs. |
| **Bot builder** | The visual editor (bot list -> bot -> triggers) used to build an agent without coding. |
| **Tool / action** | Everything the agent can do besides sending a reply: send a predefined block, transfer to an operator, collect information, send mail, call a REST API, execute JavaScript, render an iframe, and so on. These are the agent's tools. |
| **Memory / state** | Conversation scoped data the harness keeps for the agent between messages: chat variables, collected attributes, the bot workflow state and identifiers passed to an external AI service (for example a `uuid` per conversation). |
| **Model provider** | The third party or self hosted service that performs the reasoning and generation: OpenAI, Gemini, DeepSeek, Ollama, Rasa, n8n, your own REST API, and so on. |

In short:

* **Live Helper Chat = builder + harness + agent/chat interface.**
* **Your AI service (or LHC's built-in, rule based triggers) = the agent's brain.**
* **A bot = the agent configuration you build in Live Helper Chat.**

Because Live Helper Chat owns the harness, you can swap the model provider at any time without rebuilding the agent. The agent keeps the same triggers, tools, memory and escalation rules to human operators.

## Key features

Key features include:

*   Extensions with custom information collection capabilities ([collecting information](bot/collecting-information.md)).
*   AI agents that can match text or quick reply buttons, enabling navigation-style workflows, use tools (actions) and escalate to human operators.
*   AI Integrations: connect any model provider or third-party API.
*   [Rasa integration (chatbot)](bot/rasa-integration.md)
*   [Rasa integration (FAQ)](bot/rasa-faq.md)
*   [Rasa integration (intent)](bot/rasa-integration-intent.md)
*   [DeepPavlov (Sentiment analysis)](bot/sentiment-analysis.md)
*   [DeepPavlov (Sentiment analysis per message)](bot/sentiment-analysis-per-message.md)
*   [DeepPavlov (FAQ)](bot/deeppavlov-faq.md)
*   [Insult detection](https://github.com/LiveHelperChat/lhcinsult)

## How to use

1.  Navigate to:

    > System -> Live Helper Configuration -> Bot list
2.  Create a bot. After saving the bot, return to the bot list and click the bot's name.
3.  To activate the bot, edit a department and choose the bot in the department edit window.

The dashboard also has a "Bot chats" widget. Activating this widget will display bot chats. You may need to go to your account -> visible lists to enable bot chats listing.

## Understanding the agent-building workflow

*   The first step is to create a triggers group. A trigger is an action that initiates a response. Triggers can listen for multiple events, such as specific text inputs (e.g., "Hi," "Hey," "Hello") and button clicks.
*   The middle column defines the actions the bot will take when a trigger is matched. Those actions are the tools the agent can use - including the ones that hand the conversation over to a human operator.
*   The right column displays what the visitor will see.

![](/img/bot/bot-building-workflow.png)

## Data flow architecture (Bot, REST API, Webhooks, PHP-Resque, NodeJS & Elasticsearch)

The diagram below shows how a visitor message from the **Web Widget** or a third-party channel such as **Telegram** flows through Live Helper Chat, how the bot harness calls external AI/APIs, and how background workers, real-time WebSockets and Elasticsearch fit together:

![Live Helper Chat Data Flow Architecture](/img/bot/data-flow-architecture.svg)

How the pieces work together:

1. **Inbound message (Web Widget or Telegram / 3rd-party):**
   * A **Web Widget** visitor sends messages over HTTP directly to the Live Helper Chat PHP core.
   * **Telegram** (or WhatsApp, SMS, etc.) POSTs a JSON payload to an [Incoming Webhook](development/incoming-webhooks.md) (`/webhooks/incoming/<id>`), which extracts the message and `chat_external_id`, creates or appends to the LHC chat, and hands it to the bot engine.
2. **Bot engine (Harness) & MySQL:**
   * Live Helper Chat persists the chat, messages and conversation state (`chat_variables`) in **MySQL**.
   * The bot engine matches triggers, events and conditions, executes built-in tools (text, buttons, transfer to human, **Bot REST API**), and fires internal hooks (`chat.addmsguser`, `chat.web_add_msg_admin`, `chat.close`, etc.).
3. **Bot REST API & PHP-Resque (`lhc-php-resque`):**
   * When a trigger calls an external AI/LLM (OpenAI, Gemini, Ollama, n8n, custom CRM) via [Bot REST API](bot/rest-api.md), it can run inline (`http` mode) or be queued through **Redis** to **PHP-Resque** background workers (`resque` mode) so slow API calls do not block `php-fpm`.
   * Responses (text, streaming chunks, or JSON tool/trigger actions) are saved back into LHC and executed by the harness.
4. **Webhooks -> Outbound channel replies:**
   * [Webhooks](development/webhooks.md) (hook-based or continuous via cron) listen to LHC events (for example `chat.web_add_msg_admin` when an operator or bot replies), check conditions (such as `iwh_id` or `scope`), and trigger a **Bot REST API** call — ideally via **PHP-Resque** — to deliver the reply back to Telegram/WhatsApp using `chat_external_id`.
5. **Real-time delivery via Redis & NodeJS-Helper:**
   * LHC Core and PHP-Resque publish live events (new messages, typing indicators, and AI token streams) to **Redis** Pub/Sub.
   * [NodeJS-Helper](node-js.md) pushes those updates over **WebSockets** directly to the **Visitor Web Widget** and **Operator Back Office**.
6. **Search, views & analytics via Elasticsearch:**
   * **Elasticsearch** stays synced with **MySQL** via cronjobs and PHP-Resque indexing jobs, powering fast full-text search, saved Views, high-volume statistics, sentiment analysis, and optional vector/RAG lookups.

### Visitor Web Widget message to LLM flow

Step-by-step data flow from the moment a visitor sends a message in the browser widget until they receive the LLM response (including optional real-time streaming via Redis + NodeJS):

![Visitor Web Widget to LLM Data Flow](/img/bot/visitor-to-llm-flow.svg)

### Telegram / 3rd-party channel message to LLM flow

Same LLM flow when the message starts from Telegram, WhatsApp, or another external channel via an [Incoming Webhook](development/incoming-webhooks.md) and returns through an outbound [Webhook](development/webhooks.md) + [Bot REST API](bot/rest-api.md):

![Telegram to LLM Data Flow](/img/bot/telegram-to-llm-flow.svg)

### LLM tool call (intention) with third-party REST API flow

When the LLM decides to invoke a tool/function instead of replying directly with text, the LHC bot harness matches the function name to a bot trigger, executes a third-party [Bot REST API](bot/rest-api.md) (or native LHC action), feeds the `function_call_output` back to the LLM, and delivers the final grounded reply to the visitor:

![LLM Tool Call and Third-Party REST API Flow](/img/bot/tool-call-rest-api-flow.svg)

## Types of Bot Replies and Agent Tools

*   Basic
    *   [Send text](bot/text.md)
    *   [Collect custom attribute](bot/collecting-information.md)
    *   [Button list](bot/button-list.md)
    *   [Send list](bot/list.md)
    *   [Send predefined block](bot/send-predefined-block.md)
    *   [Send Typing](bot/send-typing.md)
    *   [Send Video](bot/video.md)
    *   [Send Carrousel](bot/carousel.md)
    *   [Update Current chat](bot/update-current-chat.md)
    *   Intent detection
    *   Check for pending intentions
    *   [Check for conditions to proceed](bot/check-conditions.md)
    *   [Search for default actions on message](bot/match-action.md)
    *   [Restrict execution more than defined times](bot/restrict-execution-more-than-defined-times.md)
    *   [Alert icon](bot/alert-icon.md)
    *   [Send mail](bot/send-mail.md)
*   Advanced
    *   Collect information
    *   Progress
    *   Trigger to execute by response
    *   [Log action](bot/log-action.md)
    *   [Execute Javascript](bot/execute-javascript.md)
    *   Execute action
    *   [Execute trigger body](bot/trigger-body.md)
    *   [Rest API](bot/rest-api.md)
    *   [Sourceless Iframe](bot/iframe.md)

## FAQ

### Why am I seeing the offline form instead of a bot?

I have configured a bot and it's working perfectly. However, I noticed that when there are no operators online and visitors initiate a chat, an offline form appears.

This usually happens because the chat system doesn't automatically know which department the embed code is generated for, especially if you have multiple departments. As a result, it defaults to offline mode.

To resolve this, you can:

*   Set the department's online hours to 24/7.
*   Ensure that you choose the specific department when generating the embed code.
*   Note: Older versions (3.42v) displayed the offline form if the pending chats limit was reached.

### What is a payload?

A payload defines the event that should be triggered when a button is clicked.

### Does the bot learn over time (like Chatterbot), or does it purely depend on input from an administrator?

No, it doesn't learn over time. However, this functionality may be added in the future.

### Can I alternate between a bot and a human operator, or have a human interfere at a later stage?

Yes. There are specific actions available for transferring a chat to a human or to a bot.

### Do I have to add a "Pattern or event name"? Can I add more than one? For example, if someone says "Hi," "Hello," or "Morning," can I trigger the same response?

Yes, you can add multiple events to trigger the same response.

<iframe allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen="" height="315" frameborder="0" src="https://www.youtube.com/embed/Ibli7-HadYs" width="560"></iframe>

## Permissions

> 'lhgenericbot','use'

## What do basic replies look like?

#### Examples:

![](/img/bot/specials.gif)

#### Screenshot Send message

![](/img/bot/send-message.png)

#### Screenshot Button List

![](/img/bot/button-list.png)

#### Screenshot Send List

![](/img/bot/send-list.png)

#### Screenshot Carrousel

![](/img/bot/carousel.png)
