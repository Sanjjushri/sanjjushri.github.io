Title: Klow Studio: What It Is and How to Use It
Date: 2026-12-24
Category: GenAI
Tags: klow-studio, low-code, automation, workflows, no-code, ai
Slug: klow-studio-what-it-is-and-how-to-use-it
Status: published
Author: Sanjjushri Varshini Raju
Summary: An introduction to Klow Studio, a low-code workflow designer: its building blocks, how data moves between steps, and how to build, run and debug your first workflow.

Many everyday tasks follow the same shape: *when something happens, fetch some data, change it a bit, and send it somewhere*. Examples include a morning report, a reply to a customer message, a reminder when an invoice is due, or a social post drafted from a blog article.

You can write a script for each one. Then you also have to host it, schedule it, store its secrets, log its runs and fix it when it breaks. **Klow Studio** handles that part, so you can focus on the steps.

This article explains what Klow Studio is, how it's organized, and how to build your first workflow.

---

## What is Klow Studio?

Klow Studio is a **low-code workflow designer**. You build automations by placing **nodes** on a canvas and connecting them in order. Each node does one job. Together they form a **workflow** that runs on its own when its trigger fires.

Under the hood, the editor is a React app built on React Flow, and the backend is a FastAPI server that runs the workflows and stores them in MongoDB.

### What you can do with it

- Call any REST or GraphQL API and use the response
- Transform data with no-code nodes, or with a small safe expression language
- Read CSV and Excel files, scrape web pages, and query a database
- Send messages by email, Telegram, Slack, Discord or WhatsApp
- Publish to LinkedIn, Facebook and Instagram
- Use AI models (OpenAI, Gemini, Groq, Ollama, llama.cpp) as steps, with tools and memory
- Describe a workflow in plain English and have it generated

---

## Who is it for?

- **Developers** who want to automate tasks without writing and hosting a service each time.
- **Operations and business users** who want reports, reminders and notifications without code. Most of the work is filling in forms.
- **Teams prototyping AI assistants** that need to call APIs, read data and reply in chat apps.

---

## The building blocks

### 1. Workflow

A workflow is a chain: **one trigger, then steps**, running left to right.

```
[Trigger] → [Step] → [Step] → [Step]
```

### 2. Triggers: when the workflow runs

| Trigger | Fires when | Example use |
|---|---|---|
| **Manual** | You click **Run**. It can ask for inputs. | Testing, one-off jobs |
| **Webhook** | Another system calls the workflow's URL | Website form submissions |
| **Schedule** | Once, every N minutes or hours, or daily at a set time | Morning reports, reminders |
| **Telegram** | Someone messages your bot | Chat assistants |

### 3. Nodes: what the workflow does

Nodes are grouped in the **+** picker:

| Group | Examples | Used for |
|---|---|---|
| **HTTP** | HTTP Request, GraphQL, Check Links | Calling APIs |
| **Data** | Code, Edit Fields, Filter, Sort, Limit, Merge, Aggregate, Remove Duplicates, Date & Time, Crypto | Shaping and calculating |
| **Flow** | Continue If, Stop and Error, Wait, Loop Until, For Each, Execute Workflow, Run Workflow Later | Control and branching |
| **Web** | HTML Scrape, Extract Links | Getting data from web pages |
| **Files and spreadsheets** | CSV, Read Excel, Convert to File, Extract from File | Working with files |
| **Messaging** | Send Email, Slack, Discord, Telegram, WhatsApp | Notifying people |
| **Apps** | LinkedIn, Facebook, Instagram, Shopify, Brave Search | Third-party services |
| **Database** | MongoDB | Saving and reading your own data |
| **AI** | AI Agent, Classify, Text to Workflow | Using language models |

### 4. Credentials: keys stored safely

API keys and tokens are saved once under **Credentials** and picked from a dropdown in each node. They're **encrypted** in the database (AES-256-GCM). After saving, they're never shown again: the app only shows the last 4 characters. Each credential belongs to one user.

### 5. Activity: what happened

Every run is recorded with its status (**Running**, **Succeeded**, **Failed**) and what triggered it. Click a run to see every step's inputs and outputs. This is where you debug.

---

## How data moves: `body` and aliases

This is the core idea of Klow Studio.

- Every node has a short name called its **alias**. The trigger's alias is always `start`.
- Every node stores its result in a shared object called **`body`**, under its alias.
- Any later node can read an earlier result with a **path** in double braces.

```
body
├── start      ← the trigger's data (a message, form fields, inputs)
├── http       ← an HTTP node: output, statusCode, headers
└── code       ← a Code node: result
```

| You write | You get |
|---|---|
| `{{body.start.name}}` | An input called `name` from the trigger |
| `{{body.http.output.city}}` | The `city` field of the API's JSON response |
| `{{body.http.statusCode}}` | The HTTP status, e.g. `200` |
| `{{body.code.result}}` | Whatever the Code node computed |

Paths follow the shape of the data. A dot steps into an object (`.city`), and `[0]` picks the first item of a list.

You can mix paths with plain text in any field:

```
Hello {{body.start.name}}, your order {{body.start.orderId}} has shipped.
```

---

## The Code node

When no dedicated node fits, the **Code** node computes a value with a small, **sandboxed**, Python-like language.

```
t = strip(body.start.name)
greeting = "Hello " + upper(t)
{"text": greeting, "length": len(t)}
```

- Each `name = ...` line creates a variable.
- The **last line is the result**, available to later nodes as `body.code.result`.
- Inside Code you write `body...` **without** `{{ }}`.
- List comprehensions work: `[r.name for r in body.csv.rows if number(r.age) > 30]`.
- Only a fixed set of functions is available, for example `len`, `str`, `number`, `upper`, `lower`, `strip`, `split`, `join`, `replace`, `contains`, `sum`, `min`, `max`, `sorted`, `unique`, `json_parse`, `now`, `date` and `today`.
- Imports and method calls such as `text.upper()` are **blocked on purpose**. This keeps workflows safe to run on a shared server.

---

## AI in Klow Studio

### AI Agent

The **AI Agent** node answers a prompt and returns its reply as `body.<alias>.output`. It has three connectors along its bottom:

- **Chat Model** (required): OpenAI, Gemini, Groq, Ollama or llama.cpp, each using its own credential.
- **Memory** (optional): remembers the last few exchanges per session, so the agent can hold a conversation.
- **Tools** (optional): the agent decides when to use them. They include an HTTP Request Tool, a Read Web Page Tool, a Calculator, a MongoDB Tool, Brave Search, a Data Analysis Tool for spreadsheet rows, and a Workflow Tool that runs another workflow.

The Data Analysis Tool is worth a mention. The model writes a small query, such as "top segment by sales", and the app computes the numbers exactly. The model never adds up figures itself.

### Text to Workflow

Add a **Text to Workflow** node, write what you want ("Every morning, fetch the weather and email me a summary"), attach a chat model and click **Generate workflow**. The server checks the generated design before it reaches the canvas:

- only nodes this server can run are accepted
- fields must be valid
- references must point to earlier steps

You get the nodes plus a to-do list of things to finish, such as credentials to select.

---

## Your first workflow, step by step

Let's build a workflow that takes a word, sends it to an API that reverses text, and returns the result. Suppose the API works like this:

```bash
curl "https://api.example.com/reverse?input=one"
# {"input": "one", "output": "eno"}
```

### 1. Create the workflow

Open **Workflows** and create a new one. The canvas shows a single **+**.

### 2. Add a Manual Trigger with an input

1. Click **+** and pick **Manual Trigger**.
2. Click the trigger and add an input of type **text**, named `name`.

### 3. Add an HTTP node

1. Click the **+** after the trigger and pick **HTTP**.
2. Set **Method** to `GET`.
3. Set **URI** to `https://api.example.com/reverse`.
4. Under **Advanced parameters**, open **Queries** and add key `input` with value `{{body.start.name}}`.

### 4. Run it

Click **Run** and enter `hello`. Open the HTTP step's output. It shows:

```json
{ "input": "hello", "output": "olleh" }
```

The reversed text is at `{{body.http.output.output}}`. You can now add a step that sends it anywhere: an email, a Slack message or a chat reply.

---

## Going live: Draft, Published and Enabled

- **Draft:** you're still editing. Only manual runs work.
- **Published and Enabled:** the workflow is live. Webhook, Schedule and Telegram triggers only fire in this state.

Published and Enabled are **separate switches**. A workflow that's Published but not Enabled won't respond to anything. This is a common reason a workflow seems to do nothing.

---

## Debugging with Activity

When something doesn't work:

1. Open **Activity** and find the run.
2. Look at the canvas. Each step shows ✓ or ✕ and how long it took.
3. Click the failed step and read its **inputs** (with paths already filled in) and its **error**.

| What you see | Likely cause |
|---|---|
| No run at all | The workflow isn't enabled, or the trigger isn't set up |
| HTTP failed, status 401/403 | Wrong or missing API key |
| `No field 'x'` | A path uses an alias or field that doesn't exist |
| Run succeeded, nothing sent | A **Continue If** stopped the run |

---

## What people build with it

These are the kinds of workflows Klow Studio is used for:

- **Scheduled digests:** fetch news or data every morning, summarize it with AI, and send it to a chat or channel.
- **Chat assistants:** answer questions on Telegram or WhatsApp, look up orders, or hand the conversation to a person.
- **E-commerce follow-ups:** order updates, reorder reminders, abandoned-cart nudges and review requests.
- **Lead capture:** a website form hits a webhook, AI qualifies the lead, and the owner is notified.
- **Content pipelines:** turn a blog article into social media drafts, approve them in chat, then publish.
- **Spreadsheet Q&A:** upload a sales sheet and ask questions in plain language.
- **Simple APIs:** a webhook plus **Respond to Webhook** turns a workflow into an HTTP endpoint.

---

## Tips for building workflows

1. **Write the idea in one sentence first.** "When X happens, get Y, and send Z." Each phrase becomes a node.
2. **Test APIs outside Klow first** with curl or the API's docs. The JSON you see is what lands in `body.<alias>.output`.
3. **Build one node at a time.** Run the workflow, check Activity, then add the next node.
4. **Prefer dedicated nodes** (Filter, Sort, Edit Fields) over Code when they fit. They're easier for others to read.
5. **Keep secrets in Credentials,** not in plain fields.
6. **Plan for bad input:** empty values, unexpected text, "not found" responses.

## Limits to know

- **Short runs:** each step's waiting time is capped at **5 minutes**.
- **Sub-workflows:** workflows can call other workflows up to **3 levels** deep.
- **Webhook and Schedule triggers** need the workflow to be Published and Enabled. On serverless hosting, schedules rely on a cron calling the server every minute.
- **Telegram bots:** a bot connected to one Klow server can't also be polled by another server.

---

## Wrapping up

Klow Studio comes down to a few ideas:

- **Triggers** start workflows.
- **Nodes** do one job each.
- **`body`** carries every result forward under each node's alias.
- **Activity** shows you exactly what happened.

Once those make sense, you can turn most "when this happens, do that" tasks into a workflow without hosting any code yourself.
