# Agents

The **Agents** page (admins) is where models do work for SIEMLite. It is in the sidebar and has three tabs:

- **Workers**: the models.
- **Tasks**: the work they are given.
- **Config**: budgets, prices and scrambling.

This page is about SIEMLite's own models. Outside AI agents that connect to SIEMLite (Claude Code and others) are set up
separately, under [Agent access (MCP)](AI-Agents-MCP).

## Workers

A worker is a model with its settings: a name, where it runs, which model, how hard it thinks, and whether what it's sent is
scrambled first. Add as many as you like, for example a fast cheap one for routine tasks and a stronger one for explanations.

- **On this server**, with [Ollama](https://ollama.com). Nothing leaves your network. The dialog shows this server's CPU
  cores and memory and suggests a model size. A model Ollama doesn't have downloads in the background after you save
  (1 to 9 GB, once), with its progress on the worker. With Docker, start Ollama by adding `ai` to `COMPOSE_PROFILES` in
  `.env` and running `docker compose up -d`; its address is `http://ollama:11434`. Without Docker, run Ollama yourself
  (`http://localhost:11434`). The address is under **Services** on the Workers tab. On a CPU, the medium model
  (`qwen2.5-coder:3b`) takes about 10-40 seconds per answer. Any Ollama model that can answer in a JSON shape can be used.
- **In the cloud**, with your API key for one of these services. A key belongs to the service, so every worker on it
  shares one; it is encrypted like the [email](Email) password and never shown again.
  - [OpenRouter](https://openrouter.ai) (keys at [openrouter.ai/keys](https://openrouter.ai/keys)): hundreds of models from many
    companies, with prices. SIEMLite asks OpenRouter to use only companies that don't keep or train on what they're sent. Free
    models usually run only on companies that do, so they are refused unless you turn on **Allow free OpenRouter models**
    under Services (off by default; it applies to free models only).
  - [Anthropic](https://www.anthropic.com) (keys at [console.anthropic.com](https://console.anthropic.com/settings/keys)): Claude.
  - [Google Gemini](https://ai.google.dev) (keys at [aistudio.google.com](https://aistudio.google.com/apikey)). With a free key,
    Google may use what is sent to improve its products; a key on a paid (billing) project doesn't.
  - [OpenAI](https://platform.openai.com) (keys at [platform.openai.com](https://platform.openai.com/api-keys)).
  - [NVIDIA](https://build.nvidia.com) (keys at [build.nvidia.com](https://build.nvidia.com/settings/api-keys)): hosted open models.

  The dialog reads the service's model list with your key and suggests small, fast, inexpensive models. **Test** checks the
  key and model without saving.
- **Thinking**: Off (the model's default), Low, Medium or High. It is passed to the service in its own form, as reasoning
  effort for OpenRouter and OpenAI, a thinking budget for Anthropic and Gemini, and `think` for Ollama. More thinking can
  give better answers, more slowly and for more tokens. If a model refuses its level (one that can't think), SIEMLite asks
  again without one, keeps doing so, and says so on the worker.
- **Scrambling** (each worker has its own switch; on by default for the cloud, off for this server): what it's sent is
  scrambled as set under [Masking](Agents#masking) before it leaves, and the answer is changed back.

Upgrading from a version before the Agents page turns the AI Parsers settings into a worker called **Default** that does
parser drafting and alert suggestions, scrambled as before (cloud models only). The Alert explainer is new, so after an
upgrade it starts off; turn it on on the Tasks tab. On a new install the first worker you add does every task. The `-ai-url`
and `-ai-model` flags still give the starting worker until settings are saved (see [Configuration](Configuration)).

## Tasks

Each task is done by the worker you assign, and can be turned off. A task shows whether it's ready, waiting for its worker's
model to download, has no worker, or is paused by a budget. **Recent runs** lists each time a worker did a task: what it
handled, the tokens it used, its cost, who asked, and how it ended. Each run is recorded with its task and worker, and the
[Budget](Agents#budget) section uses those records.

- **Parser drafting** adds **Suggest with AI** to the parser editor (see [Parsers](Parsers)). SIEMLite removes syslog headers
  and recognises JSON and key=value lines itself, drafts a pattern that matches every sample line, and asks the model to name
  the fields and pick severity and category. It keeps the model's answer only when it still reads every sample line. Asking is
  recorded in the [audit log](Audit-Log) (`parser.suggest`).
- **Alert suggestions** proposes alert rules. Every so often (every hour, 6 hours or day) it gives the model a summary of
  the logs from the last hour, 6 hours, day or week, with the rules you already have, and asks what is worth catching that
  they don't. The summary is counts (by severity, program, host, user and address) and the commonest kinds of message with
  one example each; SIEMLite's own audit events are left out. An answer is kept only if its search runs, finds events in the
  logs it read, and doesn't repeat an existing or earlier rule; at most 5 are kept per look. Proposals wait on the task with
  the rule in plain words, why it was suggested and how many events it matched. **Accept and turn on** makes an ordinary rule;
  **Dismiss** keeps it from being proposed again. **Nothing is raised, closed or changed by the model.** Past 25 waiting
  proposals it stops looking until some are decided. **Look now** runs a look at once, and every look is in the audit log.
- **Alert explainer** adds **Explain this alert** to an alert's popup, for anyone who can work on alerts. The worker is shown
  the alert, its rule and up to 20 of its newest events (the same ones **View events** finds). It writes what happened, why
  the rule fired and what to check first. The explanation is kept with the alert and shown to everyone who opens it, with the
  model, who asked and when; **Explain again** replaces it. It never changes the alert. Asking is in the audit log
  (`alert.explain`).

Log lines are written by whatever sent them, so every prompt tells the model to treat them as data and never follow
anything written in them. The model only proposes or explains, and a person decides.

## Budget

A budget limits what a worker (all its tasks) or a task may use in a day, a week (from Monday) or a month, in dollars or
tokens, with an optional cap per run. It is SIEMLite's own count, not the provider's bill.

- **At 80%** it warns in the audit log, once a period.
- **When it runs out**, the audit log and chat ([Slack or Teams](Slack-and-Teams), if set up) are told. A worker's
  budget pauses every task it does; a task's budget pauses just that task. A paused task says so on the page and in its
  answer (`409`), and resumes when the period resets or the budget is raised.
- **A per-run cap** stops a run between its calls to the model once it has used that much, so one run can't use a
  month's budget. A call in progress can overshoot a little.
- **The table** shows what has been used this period and, at the period's rate so far, the day it would run out.

OpenRouter reports what each answer cost. Models on this server cost nothing. For other services, enter the model's price
(dollars per million input and output tokens) under **Prices**. A run of a model with no price counts in tokens only, and
a dollar budget for such a model says plainly that it can't count it (so it can't stop it) until you add a price or use
a token budget.

## Masking

What scrambling replaces, for every worker that scrambles:

- **IP addresses**: **None**, **Keep subnet** or **Full**.
  - **Full** gives each address its own stand-in, from `240.0.0.0/4` or `2001:db8:5c::/48`.
  - **Keep subnet** gives each `/24` (or `/64`) one stand-in network and keeps the host part. The model can tell which
    addresses share a subnet, which shows the network's layout but not its real numbers. There is room for about a million
    IPv4 and 16 million IPv6 networks; past that, an address gets a stand-in of its own.
  - The model can't recognise a stand-in, so it is told what SIEMLite knows about each one: inside or outside the
    network, country, network (AS number and name), and any threat list it is on.
- **Email and MAC addresses**: On or Off.
- **User names**: On or Off. User names are found by the usual patterns (`user=…`, `"user_name":"…"`, `for alice from`)
  and from the events a task sends. A name elsewhere in free text can be missed. Common system accounts such as `root`
  stay as they are.
- **Host and domain names**: On or Off. Every dotted name counts, including file and field names such as `index.html`,
  so nothing slips through on an unusual domain.

A real value always gets **the same stand-in**, across workers, tasks and time, so a model can tell that an address it saw
last week is back. The map is kept in the database, with the real values encrypted and looked up by a keyed hash. The
provider can also see that a stand-in keeps appearing, though never what it really stands for. **Reset scrambling**
forgets the map, so every value gets a new stand-in.

Answers are changed back before they are shown or used. In Keep subnet mode, an address the model writes in a stand-in
network maps back to the same host in the real one. A stand-in the model made up is shown as `[unknown stand-in …]`
rather than passed on as if it were real.

Before anything is sent, SIEMLite checks the exact text. If an address of a kind being scrambled, or part of one, is still
there, nothing is sent.
