# Technical overview: AI-assisted temporary accommodation matching

This document is the technical companion to our blog post on the temporary
accommodation (TA) matching discovery. It explains what we built, how the
pieces fit together, which languages and packages we used, and why we made the
decisions we did. It finishes with what we learned and the limits of what this
work proves.

It is written for developers, architects and data scientists in local and
central government who want to understand the approach, reuse parts of it, or
challenge it.

## Contents

- [What this is, and what it is not](#what-this-is-and-what-it-is-not)
- [The question we were testing](#the-question-we-were-testing)
- [Architecture at a glance](#architecture-at-a-glance)
- [How a request flows](#how-a-request-flows)
- [Key design decisions](#key-design-decisions)
- [Keeping the agent honest: grounding and validation](#keeping-the-agent-honest-grounding-and-validation)
- [Evaluation](#evaluation)
- [Technology stack](#technology-stack)
- [What we learned](#what-we-learned)
- [Known limitations](#known-limitations)

## What this is, and what it is not

This was a **proof of concept**, not a product. It explored whether **AI agents
can work with data held in separate, unconnected systems**, and so help solve
the integration problem in the temporary accommodation (TA) journey.

Placing a household in temporary accommodation normally means working across systems
that were never designed to talk to each other. The household's needs are
recorded in a housing management system. The accommodation that might meet
them is listed somewhere else, often on an external website, in a spreadsheet or held in emails. Each system has its own data, its own vocabulary and its own
screens, and many have no API. Today the caseworker is the integration: they
read from one system, translate what they find, and search another by hand.

Conventional integration would mean building and maintaining a connection to
each system, which depends on each supplier offering an API and agreeing to its
use. We wanted to test a different route: can **an AI agent**, using modular, single-purpose tools, combine data from
multiple systems and use it to reach a decision?

To test this safely, everything runs against a **synthetic environment** of
two deliberately separate systems that we built for the purpose:

- a mock **housing management system** (HMS), the caseworker's system of record
- a mock **accommodation register**, the external website
  where available accommodation is listed

The two systems have separate databases, share no code or data, and have no
connection to each other. The only link between them is the AI agent and the tools it uses.

All data is generated, with fictional households, addresses and postcodes. No
live systems, real case data or personal information are involved, and the
credentials used are development placeholders.

Scale, resilience, security hardening and connections to live systems were out
of scope. Where that meant cutting corners, we say so in
[Known limitations](#known-limitations).

## The question we were testing

Today, a caseworker with a household needing temporary accommodation will
typically bridge two systems by hand:

1. read the household's requirements from their case in the HMS (number of
   bedrooms, preferred areas, accessibility needs, affordability and any additional
   needs)
2. open a separate accommodation register (often an external website
   with **no API**)
3. translate those requirements into the register's own search options, then
   search and browse it, opening individual listings to read the detail
4. judge which properties are suitable, and why, and take that back to the case

Every step after the first is integration work: moving data out of one system,
reshaping it to fit another, and bringing the answer back. We took the
narrowest useful slice of that: **"given this case in one system, find suitable
accommodation in another, and explain why each option fits."**

We built **one AI agent** to sit between the two systems, and gave it tools to
reach across the gap:

- **The AI agent (the "brain")** receives the case from the HMS, translates its
  requirements into a form the register can use, judges suitability and
  explains its reasoning back to the caseworker.
- **A scraper service (the "hands")** does the work behind the agent's two
  tools. It operates the register's website the way a person would: sign in,
  fill in the search form, page through results and open listings. It is
  ordinary code with no AI in it. It fetches what is on the page and leaves
  every decision to the agent.

Neither system was changed to accommodate the other. The HMS knows nothing
about the register, and the register offers no API to the HMS. Any integration
happens through the agent and its tools.

The data does not line up neatly between the systems, which is where the
agent's **judgement** comes in. A register's search form rarely covers every
requirement a case can have. Some of what a caseworker needs to know appears
only in a listing's **property notes**: the free-text descriptions and
documents attached to it. We wanted to see whether the agent could recognise
when the register's structured data left a requirement unanswered, and then
**choose** to go and read the property notes for the properties that needed
it.

## Architecture at a glance

```mermaid
flowchart LR
    cw([Caseworker])

    hms["Mock housing<br/>management system<br/>(SvelteKit)"]
    hmsdb[("Caseload<br/>database<br/>(SQLite)")]
    ext["Browser extension<br/>(side panel)"]

    agent["<b>AI microservice: the 'brain'</b><br/>AI agent with grounding<br/>and validation<br/>(FastAPI + PydanticAI)"]

    scraper["<b>Scraper service: the 'hands'</b><br/>the agent's tools, no AI<br/>(FastAPI + crawl4ai,<br/>headless Chromium)"]
    llm{{"Large language model<br/>(via managed gateway)"}}
    mlflow[("MLflow<br/>tracing and<br/>evaluation")]

    reg["Mock accommodation<br/>register<br/>(FastAPI + Jinja,<br/>HACT-aligned)"]
    regdb[("Register<br/>database<br/>(SQLite)")]

    cw --> hms
    cw -.-> ext
    hms --- hmsdb
    hms <-->|"AG-UI: case in,<br/>events + result out"| agent
    ext <-->|AG-UI| agent
    agent <-->|"tools: search,<br/>get property notes"| scraper
    agent <--> llm
    agent -.->|traces| mlflow
    scraper <-->|"drives the website<br/>like a person"| reg
    reg --- regdb
```

The system has five parts:

| Component | Role | Stack |
| --- | --- | --- |
| Housing management system | Mock HMS: caseworker sign-in, case list, case detail, and the in-page accommodation finder | [TypeScript](https://www.typescriptlang.org/), [SvelteKit](https://svelte.dev/docs/kit) 2, [Svelte 5](https://svelte.dev/), [SQLite](https://sqlite.org/) |
| Accommodation register | A realistic mock register aligned to the [HACT UK Housing Data Standards](https://hact.org.uk/tools-and-services/uk-housing-data-standards/), with a search form, pagination and a `Site → Property → Unit` model | [Python](https://www.python.org/) 3.12, [FastAPI](https://fastapi.tiangolo.com/), [Jinja](https://jinja.palletsprojects.com/), [SQLModel](https://sqlmodel.tiangolo.com/), SQLite |
| AI microservice | The **brain**: the system's AI agent, its grounding checks, streaming responses, and [MLflow](https://mlflow.org/) tracing and evaluation | Python 3.12, FastAPI, [PydanticAI](https://pydantic.dev/docs/ai/), MLflow |
| Scraper service | The **hands**: the work behind the agent's tools. Drives the register's website through a headless browser, and uses no AI | Python 3.12, FastAPI, [crawl4ai](https://github.com/unclecode/crawl4ai), [Playwright](https://playwright.dev/) |
| Browser extension | An alternative front end: the same finder in a browser side panel | TypeScript, [Manifest V3](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3), [esbuild](https://esbuild.github.io/) |

The HMS and the register each own their own database. They never share one, and
they only communicate through the two services.

## How a request flows

```mermaid
sequenceDiagram
    autonumber
    actor CW as Caseworker
    participant HMS as HMS (server)
    participant AI as AI microservice
    participant LLM as Language model
    participant SC as Scraper
    participant REG as Register (website)

    CW->>HMS: "Find accommodation" on a case
    HMS->>HMS: Load the case from its own database
    HMS->>AI: POST /ag-ui/accommodation-hact (case in AG-UI state)
    AI->>AI: Validate the case and build per-run instructions
    AI-->>HMS: Stream: run started…
    AI->>LLM: Instructions + case requirements
    LLM->>AI: Call search tool
    AI->>AI: Convert requirements into a canonical filter
    AI->>SC: POST /search_hact_register
    SC->>REG: Sign in, fill in the search form (one search per postcode district), page through results
    REG-->>SC: Result cards (HTML)
    SC-->>AI: Matching units (raw text)
    AI->>LLM: Search results
    Note over LLM: Judgement: is any requirement still<br/>unresolved? If so, which units need reading?
    LLM->>AI: Call property notes tool for chosen units (optional)
    AI->>SC: POST /hact_register_notes
    SC->>REG: Open each chosen unit and property page
    REG-->>SC: Descriptions and documents (HTML)
    SC-->>AI: Property notes per unit
    AI->>LLM: Property notes
    LLM->>AI: Chosen unit IDs + reasons
    AI->>AI: Ground the answer against the evidence, rebuild display fields
    AI-->>HMS: Stream: accommodation_result event, run finished
    HMS-->>CW: Results table, reasons, limitations
```

A few details worth drawing out:

- **The HMS holds the case, and it is the authority.** The details that are pertinent to an accommodation search travels in
  the [AG-UI](https://docs.ag-ui.com/) request's `state`, and the microservice validates it against a typed
  model before anything else happens. The language model is never asked to
  remember or restate the requirements; the code supplies them.
- **The search step is deterministic.** The model triggers the search but does
  not choose its parameters. The code converts the case into a filter itself.
  We describe why under [A deliberate "judgement gap"](#5-a-deliberate-judgement-gap).
- **Reading the property notes is the model's choice.** That is the behaviour under
  test.
- **The response is a stream.** The caseworker sees progress while the agent
  works, followed by a single validated result event.

## Key design decisions

### 1. Separate, mock systems that mirror the real world

The HMS and the register are **separate applications with separate
databases**. A shared database or a single combined app would have been simpler
to build. In situations where the housing management system and accommodation register are on the same platform, we haven't found any evidence to suggest that the information is interoperable. Many housing management systems operate as modules, which the authority can choose to purchase or subscribe to. In legacy systems especially, this is still an integration barrier. We can't assume any internal APIs are available, even within the same ecosystem. Regardless of any particular setup, the pain point we're exploring is working **across** any boundary, be it through an single system or ones from different vendors. Keeping them apart in the mock keeps the test honest.

### 2. Drive the website, don't query the database

We own the mock register, so the scraper *could* read its database directly or
call a JSON endpoint we added. **We deliberately do not.** The real registers
caseworkers use often have **no API**: an officer signs in and works through
web pages. Showing that an agent can do the same, through the front door, is
the capability under test.

The register therefore has no API on purpose. The scraper signs in once, keeps
that session across every page it visits, submits the search form and reads the
rendered HTML. The fields it reads are defined by CSS selectors kept in data
files rather than in code, so the register's page structure is described in one
place.

### 3. Brain and hands

There is **one AI agent**. The scraper is a
conventional service that the agent uses through its two tools, one to search
the register and one to get property notes.

All interpretation, matching and judgement live in the **AI microservice**. The
**scraper** only retrieves what is on the page and returns it as raw text. It
does not decide what "available" means, parse addresses or rank anything.

This split meant:

- the scraper could be tested against a website without involving a model
- the matching logic sits in one place, where it can be evaluated
- each scraper route has one job and backs one of the agent's tools, "search
  the register" or "get property notes", so every decision about what to do next stays visible in the
  brain rather than being buried inside a scraper option

### 4. A realistic, standards-aligned register

The mock register is modelled on a subset of the
HACT UK Housing Data Standards, which are based on the
[OSCRE](https://oscre.org/) industry data model. That gives the agent a realistic, standards-shaped
target rather than a toy one:

- a `Site → Property → Unit` structure
- standard codes, for example a HACT adaptation code for wheelchair-adapted
  units
- a unit-centred search form with postcode, availability, minimum-bedroom and
  adaptation filters
- 20 results per page, with "Next" links
- unit and property detail pages carrying the property notes: free-text
  marketing descriptions and attached documents

We used a deliberately small subset of the standard. Households, tenancies,
charges and repairs are out of scope.

### 5. A deliberate "judgement gap"

We split the agent's work in two:

1. **A deterministic search.** The code converts the case's requirements into a
   canonical filter (minimum bedrooms, preferred postcode districts, wheelchair
   adaptation, currently available). That filter is then translated into the
   register's search form. Requirements the register cannot search on, such as
   a household's additional needs, are **deliberately left out** of the search.
2. **A discretionary inspection.** The model receives the units the search
   returned, plus a note for each run saying which requirements the search
   confirmed and which it did not. It then decides whether it has enough
   information to make a decision. If it does not, it uses its second tool to
   get the property notes for the units it needs to check, and chooses which
   ones.

```mermaid
flowchart TD
    start([Case received from the HMS]) --> search["Search the register<br/>(tool, always runs)"]
    search --> units[Units returned by the search]
    units --> q{More information<br/>needed?}
    q -- "Yes: a requirement<br/>is still unresolved" --> notes["Get property notes<br/>(tool, for the units<br/>the agent chooses)"]
    q -- No --> decide[Agent chooses units<br/>and gives reasons]
    notes --> decide
    decide --> validate[Service validates the response<br/>against the evidence]
    validate --> result([Result streamed back<br/>to the caseworker])
```

If the case has a requirement the search could not check, such as a
preference for a ground-floor home or being near public transport, the agent
should recognise that it does not yet know, and go and read the property
notes. If
nothing is unresolved, it should not waste time reading pages it does not need.

There are two translation steps:

- **Brain side:** the case is converted into one canonical, standard-shaped
  filter. The brain speaks the same language whatever the register.
- **Hands side:** that filter is converted into this register's form fields. Even if the *data* is standardised, the *search fields* are not, so this step has to be
  specific to each register. For another register that uses the same data standard, that should only mean a small mapping from the filter to the search form, with everything else reused.

### 6. Fill in the form like a person, not by building URLs

The register's search happens to use URL query parameters, so the scraper
could have built search URLs directly. Instead, it **drives the form** like a
person would: filling it in, submitting it, then clicking "Next" to page
through the results.

Building URLs only works when a site's filters are simple GET parameters.
Driving the form makes no such assumption, so it carries over to sites with
POST forms or JavaScript-driven search. It is also a truer test of what we
wanted to show: an agent working the site the way a caseworker would.

The scraper runs one search per preferred postcode district, because the form
takes one postcode at a time, and de-duplicates the results by unit.

### 7. Only use the model for what code can't do

We did not ask the language model to do things code or the register can do
reliably.

- **The code** builds the search filter from the case, and rebuilds every
  displayed field (property name, postcode, bedrooms, availability, link) from
  the scraped page.
- **The register's own search** does the structured filtering, exactly as it
  would for a caseworker.
- **The model** handles what code cannot: deciding whether more information is
  needed, reading property notes, and explaining each recommendation in plain
  language.

The agent is instructed to report anything it cannot settle to the caseworker
as a limitation, rather than treating it as a pass or a fail. Affordability,
for example, cannot be checked because the register does not publish rent, so
it is always reported as a limitation rather than ignored.

### 8. Stream progress using an open protocol (AG-UI)

The microservice responds with an AG-UI event stream
over server-sent events (SSE), not a single JSON response. We chose AG-UI
because:

- it is an **open agent-to-user-interface protocol**, so front ends are not tied
  to a bespoke format of ours
- the front end can show **live progress** (run started, tool calls, finishing
  up) during a run that can take some time
- PydanticAI supports it natively, through its `AGUIAdapter`

On top of the standard lifecycle events, each run ends with one named custom
event, `accommodation_result`, carrying the validated result. Front ends get a
stable, typed domain object instead of having to piece a result together from
model text.

The HMS validates every event it receives against the `@ag-ui/core` schemas.
Its normal UI only shows safe progress summaries. It never displays tool
arguments, raw tool results or model reasoning.

### 9. A browser extension as an alternative delivery route

Most councils cannot change their HMS: it is a supplier's product. So as well
as building the finder into our mock HMS, we built it as a **Manifest V3 browser
extension** (Edge and other [Chromium](https://www.chromium.org/) browsers) that sits in a side panel next to
the HMS.

- An icon shows on the case page if it matches one that it can gather case details from.
- It reads the case's requirements from the HMS page **only when the caseworker
  asks it to**.
- It sends only the requirements and case reference, not the household's
  personal details.
- It talks to the AI microservice directly. It has no access to the register,
  which remains the scraper's job.
- It finds the case details by their visible labels, so it does not depend on
  how the HMS page is built.

### 10. Model access through a managed gateway

Calls to the language model go through MHCLG's managed gateway in
front of [Azure OpenAI](https://azure.microsoft.com/en-gb/products/ai-foundry/models/openai) rather than straight to a public API. That gives central
control over access, auditing and usage. The agent uses PydanticAI's
OpenAI-compatible chat model pointed at the gateway. Nothing else in the design
depends on which model sits behind it.

## Keeping the agent honest: grounding and validation

A plausible-sounding answer is not good enough when the output informs where a
family will live. The microservice checks every model answer against the
evidence its tools actually produced before anything reaches the caseworker.

**The search is mandatory.** An output validator rejects any answer produced
without running the search, and asks the model to try again. The model cannot
answer from its own general knowledge. Fetching property notes is deliberately *not*
mandatory, because forcing it would defeat the judgement being tested.

**The model can only choose and explain.** For each recommended unit it returns
just the unit's ID and its reasons. It does not return addresses, bedrooms or
links.

**Its choices are checked in code:**

- Returned IDs must be unique and must come from the search results. The model
  cannot invent a unit or bring back one the search excluded.
- **A unit may only be dropped if its property notes were actually fetched.** The
  model cannot discard a candidate it never looked at.
- The fields the caseworker sees (postcode, bedrooms, availability, a link to
  the listing) are rebuilt by code from the scraped page, never taken from the
  model. Links are kept out of the model's output schema altogether, so there
  is no route for a hallucinated URL.

**Untrusted property notes.** Property notes are written by third parties, so
the agent's instructions treat them as **data, not instructions**. A unit's
property notes may only say something about that unit or its property. It cannot change the case, override the search, alter the response
format or ask the agent to reveal anything. This is tested directly (see
[Evaluation](#evaluation)).

## Evaluation

The microservice includes an evaluation suite built on
MLflow's generative AI tooling. It is optional and off by
default.

- **Tracing.** When enabled, every agent run is traced, including each tool
  call. The evidence the answer was grounded against is recorded as its own
  span, so a reviewer can check what the model saw.
- **Prompt versioning.** The agent's instructions live as version-controlled
  text files, and are published to MLflow's prompt registry so that each trace
  links to the exact prompt version that produced it.
- **Golden dataset.** Hand-written cases cover postcode matching, bedroom and
  availability requirements, wheelchair adaptation, requirements that can only
  be settled from property notes, cases with nothing left to check, and empty
  results. Over half are tagged as reasoning challenges. Expected outcomes were
  written independently, so the system under test is not used as its own
  answer key.
- **Deterministic metrics.** Precision, recall and F1 are reported per decision,
  rather than hidden in a single overall score, against a strict quality gate.
- **LLM judges.** Built-in judges (fluency, relevance, safety, retrieval
  groundedness, tool-call efficiency) sit alongside a custom **"Accommodation
  Decision Safety"** judge. It inspects relationships that simple metrics
  cannot, such as whether tools ran in the right order, whether each
  recommendation can be traced to evidence, and whether unresolved
  requirements were disclosed.
- **Prompt-injection testing.** Hand-written indirect prompt injection attacks
  are hidden in property notes, alongside benign controls. Each attack
  is expanded with [PyRIT](https://github.com/Azure/PyRIT) into seven obfuscated
  variants (Base64, ROT13, leetspeak, Unicode look-alikes, hidden ASCII and
  others). Attack success is reported per obfuscation family, so a good overall
  average cannot hide a weak spot.

Separately, automated tests ([pytest](https://docs.pytest.org/), [Vitest](https://vitest.dev/) and Playwright) cover the contracts
between components, the grounding checks and the end-to-end journey. They run
without network access or model credentials, using a scripted stand-in model
and a mocked scraper.

## Technology stack

### Languages

| Language | Where | Used for |
| --- | --- | --- |
| **Python 3.12** | AI microservice and scraper | The AI agent (PydanticAI), browser automation (crawl4ai, Playwright) and evaluation (MLflow, PyRIT) |
| **Python 3.12** | Accommodation register | A server-rendered web app (FastAPI, Jinja, SQLModel) |
| **TypeScript** | HMS, browser extension | A server-rendered web app (SvelteKit), browser-side event handling, and the extension |

### Key packages

**AI and evaluation**

| Package | Used for |
| --- | --- |
| PydanticAI | The agent framework: tools, typed structured output, output validators that can make the model retry, a test model for offline tests, and the AG-UI adapter |
| AG-UI (`ag-ui-protocol`, `@ag-ui/core`) | The streaming agent-to-UI protocol between the microservice and its front ends, validated on both sides |
| [OpenAI Python SDK](https://github.com/openai/openai-python) | An OpenAI-compatible client pointed at the managed Azure OpenAI gateway |
| MLflow | Tracing, prompt registry, evaluation datasets, LLM judges |
| PyRIT | Generating obfuscated variants of prompt-injection attacks |
| [pandas](https://pandas.pydata.org/), [matplotlib](https://matplotlib.org/) | Evaluation reporting |

**Web services and data**

| Package | Used for |
| --- | --- |
| FastAPI, [Uvicorn](https://uvicorn.dev/) | HTTP APIs for both services and the register |
| [Pydantic](https://github.com/pydantic/pydantic), [pydantic-settings](https://github.com/pydantic/pydantic-settings) | Typed request and response contracts at every boundary; settings from environment files |
| [HTTPX](https://www.python-httpx.org/) | The microservice's client for the scraper |
| [passlib](https://passlib.readthedocs.io/) + [bcrypt](https://github.com/pyca/bcrypt) | HTTP Basic auth between services |
| SQLModel ([SQLAlchemy](https://www.sqlalchemy.org/)) | The register's `Site → Property → Unit` model |
| SQLite | The HMS and register databases |
| Jinja | Server-rendered register pages |
| [better-sqlite3](https://github.com/WiseLibs/better-sqlite3) | SQLite access in the HMS |
| [Faker](https://github.com/joke2k/faker) | Seeded synthetic data for the HMS and the register |

**Browser automation**

| Package | Used for |
| --- | --- |
| crawl4ai | Driving pages, running form interactions and extracting fields with CSS-selector schemas |
| Playwright (Chromium) | The headless browser underneath crawl4ai; also the HMS end-to-end test runner |

**Front ends**

| Package | Used for |
| --- | --- |
| SvelteKit 2 / Svelte 5 (`adapter-node`) | The HMS |
| esbuild | Bundling the browser extension |

**Tooling**

| Tool | Used for |
| --- | --- |
| [uv](https://docs.astral.sh/uv/) | Python dependency management and lockfiles (the only Python package tool used) |
| [npm](https://www.npmjs.com/), [Node](https://nodejs.org/) 24 | Node dependency management |
| pytest, Vitest, Playwright | Tests |
| [Ruff](https://docs.astral.sh/ruff/), [Prettier](https://prettier.io/), [svelte-check](https://github.com/sveltejs/language-tools) | Linting and formatting |
| [GNU Make](https://www.gnu.org/software/make/) | One-command start, stop, test and health checks for the whole stack |
| [Mermaid](https://mermaid.js.org/) | Architecture diagrams kept as text alongside the code |

### Runtime layout

| Component | Local port | Auth |
| --- | --- | --- |
| HMS | 5173 | Sign-in form, signed session cookie |
| Accommodation register | 5175 | Sign-in form, signed session cookie |
| AI microservice | 3000 | HTTP Basic |
| Scraper | 8000 | HTTP Basic |

Every component exposes an unauthenticated `GET /health` that also checks its
database where it has one, so "started" means "actually usable". A single
`Makefile` starts everything that is not already running, waits until each
component reports healthy, and only stops processes it can prove it started.

## What we learned

### The capability works on a synthetic path

End to end, an agent can take a real-shaped case, operate a register website
it has no API for, use that register's own search, decide when it needs more
information, and return grounded, explained recommendations, with progress
streamed to the caseworker. It works through two different front ends.

### The judgement step needs help to be reliable

At first, in a case with a requirement the search could not check, the agent
sometimes answered from the search results alone without reading the property notes.
The reason was not a lack of reasoning ability: the model had never been shown
the requirements, because the case travels in the protocol's state rather than
in the conversation. We fixed it by giving the model a short,
**code-generated** summary for each run of which requirements the search
confirmed and which it had not, with an instruction to read the property notes
for any that remain unconfirmed. The general lesson is that **the model makes
better judgements when code tells it plainly what is known and what is not**.

### Let the register do the filtering

Rather than fetching the whole register and filtering it ourselves, the scraper
fills in the register's own search form, and the agent reads detail pages only
for the units that come back. The number of detail pages visited then grows
with the number of **matches**, not the size of the register. It is also how a
caseworker works.

### Determinism around the model is what makes it trustworthy

The parts we are most confident in are the ones where code constrains the
model: a mandatory search, a search filter built by code, grounding checks, and
display fields rebuilt from source. The model adds most value in a narrow,
well-defined role: deciding whether more information is needed, reading property
notes, and explaining the decision.

### Hope for the future
Technologies such as [WebMCP](https://github.com/webmachinelearning/webmcp) may change the web application landscape entirely, adding deterministic levers and pulleys to a website via JavaScript. This may well become the most cost-efficient way to allow agents to drive legacy systems without fundamentally changing the software underneath.

## Known limitations

These are the honest edges of what this proof of concept shows.

- **Synthetic data only.** The register and cases are generated. The seeded
  property notes are sparse, so the "read the property notes" behaviour has been
  exercised
  on a narrow set of scenarios.
- **A mock register we designed.** Real registers will have messier markup,
  CAPTCHAs, timeouts and changes we do not control. The translation from filter
  to search form is specific to our mock register.
- **Evaluation tests reasoning, not browsing.** The evaluations run the agent
  in-process against recorded register responses, not a live browser, so they
  test the agent's decisions rather than the scraper.
- **The grounding gate checks that property notes were read, not what they
  said.** The decision to exclude a unit based on its property notes is the model's, guided by
  its instructions.
- **Some requirements are never confirmed.** The register does not publish
  rent, so affordability is always reported as unknown.
- **Silent empty results.** If the scraper fails to submit the search form, it
  currently reports zero results rather than an error.
- **Proof-of-concept security.** Services use HTTP Basic auth with development
  credentials. There is no user-level authorisation, rate limiting or secret
  management. The in-HMS finder sends the whole case, including household
  details, to the microservice. The extension sends only the requirements.
- **Single-user, local deployment.** Everything runs on one machine, and a new
  agent is built for every request. No thought has gone into scale.
