---
title: "Configuring for your environment"
linkTitle: "Configuring for your environment"
weight: 30
date: 2026-10-27
tags:
  - ai
  - pipeline
  - configuration
description: >
  Pointing the agent at your pipeline templates, setting its build folder, error triage rules, field conventions and sample uploads, and giving it standing instructions.
---

The agent's onboarding and pipeline tools follow Stroom's own conventions by default.
These settings, all under `stroom.ai`, fit them to your environment.


## The Build Folder

`builds.workspaceFolder` (default `MCP Workspace`) is the folder below `System` in which each build gets a folder of its own.

{{< stroom-tree "System" >}}
  {{< stroom-tree "MCP Workspace" "The build workspace folder" >}}
    {{< stroom-tree "acme" "A build's folder" />}}
    {{< stroom-tree "firewall" "Another build's folder" />}}
  {{< /stroom-tree >}}
{{< /stroom-tree >}}

Users who onboard sources need permission to create folders in it.

`builds.maxProcessingTasks` (default `4`) is the most tasks that process a build's own streams at once.
The processor filters the agent creates to process a build's sample streams, or to reprocess streams, run one task per stream, up to this many, so the samples are processed side by side.
Lower it to leave more of the nodes' task capacity to other processing.
Processor filters created when a build is promoted, which process a whole feed, are not affected.

{{< warning >}}
Changing `builds.workspaceFolder` leaves builds already in the old folder behind: rename the folder in the explorer tree to match.
{{< /warning >}}


## Pipeline Stages and Templates

The agent recognises each pipeline's _stage_, and looks for templates for a new pipeline of that stage, by `pipelineStages`.
The stages are:

Stage | What it does
-- | --
`translation` | Raw Events to Events.
`indexing` | Events to an index.
`discovery` | Raw structured data straight to an index, with no Events.
`reference` | A Raw Reference feed to the reference data maps that {{< xslt-func-link "lookup" >}} reads.
`records` | A source to a Records stream.
`forwarding` | Events sent on, e.g. as CEF to Kafka, or as CEF written to a file. A pipeline writing text is taken as CEF output when its XSLT, or an XSLT it imports, writes CEF lines.

Each stage has:

Property | Description
-- | --
`templateFolders` | The Explorer folders (paths from System, e.g. `System/Template Pipelines`) where the agent looks for templates for a new pipeline of this stage.
`templateNames` | Glob patterns (e.g. `Event Data (*)`) that the names of the templates in those folders must match. Empty for any name.
`schemaGroups` | The SchemaFilter `schemaGroup` values that mark a pipeline as this stage, when its elements don't say.
`streamTypes` | The StreamAppender `streamType` values that mark a pipeline as this stage, when its elements don't say.

Templates are looked for in the configured folders first, then among pipelines that working pipelines already inherit from, then in Stroom's standard templates.
If no template has the parser the samples need, the agent offers a template with its parser replaced; only if there is no translation template at all does it build an events pipeline of its own.
Likewise, only if there is no discovery template does it build a discovery pipeline of its own.
So that new pipelines inherit from your templates, make sure each stage you use (including `discovery` and `reference`) can find them.

Set the schema groups and stream types too if your templates validate against other schema groups or write other stream types.


### Where the Agent Looks for Templates

{{< warning >}}
By default, the agent only knows the templates in Stroom's standard **Template Pipelines** content pack, in `System/Template Pipelines`.
If your own templates are anywhere else or named differently, including any Elasticsearch indexing or discovery templates, set each stage's `templateFolders` and `templateNames` to them.
Otherwise the agent can't find them, and new pipelines won't inherit from them.
{{< /warning >}}

The defaults are:

Stage | `templateFolders` | `templateNames`
-- | -- | --
`translation` | `System/Template Pipelines` | `Event Data (*)`
`indexing` | `System/Template Pipelines` | `Indexing`
`discovery` | None | None
`reference` | `System/Template Pipelines` | `Reference Data`

The standard content pack has no discovery template, so the `discovery` stage finds none until you configure it, and the agent offers to build a discovery pipeline of its own.
Nor does the `indexing` stage look for Elasticsearch indexing templates by default, as the standard `Indexing` template writes to a Lucene index.

Setting a list replaces its default, so to keep the standard templates as well as your own, list both.
For example, for Elasticsearch indexing and discovery templates in a folder of their own:

```yaml
appConfig:
  ai:
    pipelineStages:
      indexing:
        templateFolders:
        - "System/Template Pipelines"
        - "System/Template Pipelines/Elasticsearch"
        templateNames:
        - "Indexing"
        - "Indexing - Elasticsearch"
      discovery:
        templateFolders:
        - "System/Template Pipelines/Elasticsearch"
        templateNames:
        - "Raw to Elasticsearch"
```

These can also be set in the [Properties]({{< relref "docs/user-guide/properties" >}}) screen, e.g. `stroom.ai.pipelineStages.indexing.templateFolders`, with the list written as a [delimited string]({{< relref "docs/user-guide/properties#list-data-type" >}}), e.g. `|System/Template Pipelines|System/Template Pipelines/Elasticsearch`.


## Error Triage Rules

The agent triages pipeline errors as **blocking** (must be fixed), **review** (may be caused by the pipeline's own content) or **benign** (report only), using Stroom's own rules.
`errorTriage.rules` adds your environment's rules, checked in order before Stroom's; the first to match decides.

Each rule is a mapping, which may give:

Field | Matches
-- | --
`severity` | A list of `FATAL`, `ERROR`, `WARNING` and `INFO`.
`element` | A glob on the element's id (case is ignored).
`own` | `true` for an element the pipeline sets itself, `false` for one it inherits.
`message` | A regular expression found in the error message (case is ignored).

and must give its `class` (`blocking`, `review` or `benign`) and `reason`.

A rule may also give `cause: true`, for an error that loses text, such as a record a parser drops.
The errors that follow such an error in a stream may only be its consequences, so its group is listed first in its class, and the other blocking and review groups say they may follow from it.
Stroom's own rules mark a Data Splitter's lost records this way.

In `config.yml`, the rules are a YAML list of mappings.
For example, so that lookup misses for accounts not in reference data are reported but not fixed:

```yaml
appConfig:
  ai:
    errorTriage:
      rules:
      - element: decorationFilter
        severity: [WARNING, INFO]
        message: lookup
        class: benign
        reason: User decoration miss for accounts not in reference data
```

In the [Properties]({{< relref "docs/user-guide/properties" >}}) screen, `stroom.ai.errorTriage.rules` is a JSON array of objects with the same fields:

```json
[{"element": "decorationFilter", "severity": ["WARNING", "INFO"], "message": "lookup", "class": "benign", "reason": "User decoration miss for accounts not in reference data"}]
```

Each rule must have a valid `class` and a `reason`, and its `message` must be a valid regular expression; otherwise the tools that triage errors fail.

Errors a user tells the agent are benign during onboarding are also recorded in the source's documentation.


## Field Conventions

When indexing, the agent names fields following a convention that the user chooses: Elastic Common Schema (`ecs`) or Stroom's flat naming (`stroom-flat`).
It can also follow the fields of an index you point it at.
For Elasticsearch, an example index template you give (or an existing index in Stroom) comes first, and a convention only without one.
The conventions are served to MCP clients as resources (`stroom://conventions/<name>`).


## Sample Uploads

Samples on a user's machine are uploaded through Stroom's MCP endpoint, which must be turned on (`mcpEndpoint.enabled`, on by default), with the commands the agent gives (see [Sample Data]({{< relref "onboarding#sample-data" >}})).
`sampleUploads.maxUploadMb` (100), `sampleUploads.commandsLast` (15 minutes) and `sampleUploads.maxPendingPerUser` (20) limit them (see [Deploying the MCP endpoint]({{< relref "../agent-tools/deployment" >}})).


## Standing Instructions (AGENTS Documents)

Give the agent your environment's own rules in {{< stroom-doc "Documentation" >}} documents named `AGENTS`, the equivalent of an `AGENTS.md` file.
An `AGENTS` document in a folder applies to everything in that folder and below it, e.g. `/Feeds/AGENTS` for every feed.

{{< stroom-tree "System" >}}
  {{< stroom-tree-doc "Documentation" "AGENTS" "Applies to everything" >}}
  {{< stroom-tree "Feeds" >}}
    {{< stroom-tree-doc "Documentation" "AGENTS" "Applies to every feed" >}}
    {{< stroom-tree "ACME" >}}
      {{< stroom-tree-doc "Documentation" "AGENTS" "Applies only to the ACME feeds" >}}
      {{< stroom-tree-doc "Feed" "ACME-FIREWALL-EVENTS" >}}
    {{< /stroom-tree >}}
  {{< /stroom-tree >}}
{{< /stroom-tree >}}

Working on the `ACME-FIREWALL-EVENTS` feed, the agent reads all three, starting with the one in `System`.
The agent reads those that apply to the folders, feeds and documents it works on, most general first, as the user (so only those they can view), e.g.:

* How XSLT is written, and how fields are mapped
* How feeds, pipelines and other documents are named
* Folders that searches should leave out

Each read is recorded in the audit log.

Some sections of an `AGENTS` document are applied by the tools themselves, not only given to the agent.
Each is a heading followed by bullets of the form `- key: value, value`:

* `## Required imports`: shared XSLTs that every XSLT of a stage imports (stages: `translation`, `records`, `indexing`, `reference`, `cef`).
  Every XSLT the agent generates for that stage imports them, and one written by hand without them is refused when saved.

  ```markdown
  ## Required imports
  - translation: Stream-Meta-V1
  - indexing: Common-Index-V1, Lookups-V2
  ```

* `## Component templates`: Elasticsearch component templates your index templates always (`include`) or never (`exclude`) use.
  The index templates the agent proposes follow them, and a template that breaks them is pointed out.

  ```markdown
  ## Component templates
  - include: logs-ilm-90d, org-base
  - exclude: legacy-base
  ```

* `## Documentation`: how a pipeline's documentation lays out its field mapping: by event type (the default: the fields every event type has in one table, then a table per event type), or `compact` (one table).

  ```markdown
  ## Documentation
  - field mapping: compact
  ```

* `## Fields`: the fields that hold a thing in the data sources where the document applies, e.g. which field holds the user in an index.
  [Activity timelines]({{< relref "../ask-stroom-ai/activity-timelines" >}}), sequences of events and comparisons of a person's activity read them, so they don't have to ask or guess.

  ```markdown
  ## Fields
  - user: Initiator.Id, user.name
  - person: user.id
  - host: host.name
  - category: Category
  ```

  Each line names a thing, then one or more fields, the first that an index has being used.
  The things are:

  Key | The field that holds
  -- | --
  `user` | The account that acted.
  `person` (or `person id`) | The person who acted, as one id across all their accounts.
  `target user` | The account that was acted on.
  `target person` (or `target person id`) | The person who was acted on.
  `host` | The host.
  `application` (or `process`) | The application or process.
  `object` | What was acted on, e.g. a file or a destination.
  `element` (or `event detail`) | The event's EventDetail element, e.g. `Authenticate`.
  `action` | Its Action, e.g. `Logon`.
  `event type` (or `event code`) | The source's own code for the kind of event.
  `title` | A window's title.
  `text` (or `message`) | The event's message.
  `session` (or `session id`) | A session id.
  `feed` | The feed.
  `category` | A category, such as a web proxy's category of site, used as the default categories when comparing a person's activity.
  `country` | A country, used for location when comparing a person's activity.
  `domain` | An account's domain, where the account is written without one, used by the `## Accounts` naming rules.
  `run as` | The account an elevation ran as (e.g. `sudo` or _Run as administrator_), used to find a person's other accounts.

  A field given in the request itself comes first, then the most specific `AGENTS` document's, then the index's own plan and the field conventions.
  Bullets in the section without a `key:` are left to the agent.

* `## Event types`: an event type's role in an activity timeline, where the event-logging schema doesn't make it plain.
  The type is its TypeId, or its element and Action, e.g. `Process/Execute`.
  The role is one of `focus` (a window or application coming to the front), `active`, `idle`, `open`, `close`, `action` or `ignore`, or `period_start <kind>` and `period_end <kind>` (optionally `by <key>`) for a state the user was in, such as `remote_session` or `on_site`.

  ```markdown
  ## Event types
  - Tun-Ascend: active
  - Tun-Descend: idle
  - Heartbeat: ignore
  - Badge-In: period_start on_site by Site
  ```

  A timeline reads these after any given by the request, a skill or the translation's own catalogue of event types, and before the schema's.
  It offers the lines to add for the types it had to classify itself.

* `## Sources`: in an `AGENTS` document at the top of the tree, `- timeline: <index>, <index>` names the indexes an activity timeline reads when it isn't told which, and no form can ask (e.g. over MCP).

  ```markdown
  ## Sources
  - timeline: Endpoint Events, VPN Sessions, Proxy Events
  ```

* `## Exclusions`: event types at an object to leave out of activity timelines of the indexes where the document applies, each an event type and an object, exact or a prefix ending in `*`.
  They are left out with no form, and the timeline says which document left them out.
  `check_instructions` points out a line naming no object: leave out a whole type with the `ignore` role in `## Event types` instead.

  ```markdown
  ## Exclusions
  - web.get: https://telemetry.example.net/*
  ```

  [Comparisons of a person's activity]({{< relref "../ask-stroom-ai/compare-activity#checked-before-scoring" >}}) score each line's own days, so activity an exclusion hides from timelines can't grow unseen.

* `## Fields to keep`: fields read with each event of an activity timeline and written as columns of its `events.csv`, at most 10 a source, e.g. to sum the bytes sent in each span.
  Each line names an index, or `*` for every source; a field the index doesn't have is left out, and the timeline says so.

  ```markdown
  ## Fields to keep
  - Proxy Events: bytes_out, destination.domain
  ```

* `## Characterise`: how the indexes' fields are used when an activity timeline works out what a person was working on: `use:` (the only fields the model is given), `ignore:` (fields never given), `transform <field>:` (operations on a field's value, which change the timeline's event and span labels too) and `by event type <type>:` (the fields read for a type's application, title, object, text or action).
  It shapes only what the model is given, never the timeline's tables or evidence.
  The most specific document's line of each kind is used, and a running skill's line of a kind overrides it, except that `ignore` lines are joined: a field any document ignores stays ignored.
  The skills page has [every operation]({{< relref "../ask-stroom-ai/skills#characterise" >}}).

  ```markdown
  ## Characterise
  - ignore: url.query
  - transform url.original: query names only; mask tokens
  - transform EventDetail/*/Action: replace /^ScreenLock$/ with Lock screen
  ```

* `## Accounts`: how to tell a person's other accounts, such as an admin account or an account in another domain, in indexes read by logon id, where those accounts don't carry the person id.
  [Activity timelines]({{< relref "../ask-stroom-ai/activity-timelines" >}}) and [comparisons of a person's activity]({{< relref "../ask-stroom-ai/compare-activity#other-accounts" >}}) apply it.

  ```markdown
  ## Accounts
  - domain CORP: admin {user}_a, admin adm-{user}
  - any domain: {user}-test
  - never: svc_*, scanner-*
  - not linked: alex.chen_old
  - linked: sam.patel to sp-admin
  - identity: Elastic Index Identities {4a1f0c2e-6d3b-4e8f-9a51-2c7d8e0b3f19}, person Persona.Id, accounts Persona.Accounts.Name
  ```

  Line | What it says
  -- | --
  `domain <domain>: <shape>, ...` | Shapes of a person's own accounts in one domain, each an optional label (e.g. `admin`) and a pattern holding `{user}` once, `{user}` being the person's account without its domain. The domain is read from the account (`CORP\alex.chen` or `alex.chen@corp.example`), else from the `## Fields` `domain:` field.
  `any domain: <shape>, ...` | The same, for an account in any domain.
  `never: <glob>, ...` | Accounts that are never a person's own, such as service, shared, scanner or machine accounts. They are never linked, and the [population screen]({{< relref "../ask-stroom-ai/compare-activity#accounts-in-a-screen" >}}) leaves them out of the people it ranks.
  `not linked: <account>, ...` | Accounts never linked to anyone, whatever the shapes say.
  `linked: <account> to <account>, ...` | Accounts linked, whatever the shapes say.
  `identity: <type> <name> {<uuid>}, person <field>, accounts <field>` | An _identity source_: an index tying each person id to the accounts they hold.

  An account is decided by the first of these that decides it: your word in the chat, the exceptions (`not linked:` and `linked:`), an identity source, `never:`, a domain's shapes, then any domain's.
  Only then is the evidence weighed: an elevation naming both accounts, or the two used on the same host within 15 minutes on two or more days.
  A name match alone (`alex.chen` within `alex.chen_a`) never links two accounts: a timeline puts an account nothing decides to you in a form.
  Each result names the line or evidence that linked or blocked an account, and a link a rule makes but that the two accounts never bear out together is said to be worth a look.
  An account that a person elevated to and that others also ran as in the period is shared, never linked to one person.
  A link you confirm or reject in the chat is kept for that chat only, never written as a line; the agent offers a `not linked:` line for a link you reject, and a domain's rule where several links you confirmed follow one shape.

  The identity source's index is named by its type (`Elastic Index` or `Lucene Index`), then its name, its uuid in braces, or both; the fields are your site's.
  Optional parts give a field marking privileged accounts (`privileged <field>` or `privileged <field> = <value>`), and for an index of periodic dumps, the array of people and the dump's time field (`people <array>`, `time <field>`).
  An Elastic Index whose accounts are nested in each person's document, a flat Elastic Index of a document an account, and a Lucene index are each read as they are held.
  Of periodic dumps, the latest at or before the end of the period is read, each person's accounts being those of the last dump they were in, and the result says which dumps a person was in; no one is taken to have left because they are missing from one.
  The most specific document's `identity:` line is used by every tool unasked; a skill's line overrides it for the skill's runs, and one named in your request overrides both.
  Where no line names one, the agent looks for an identity source only when you ask, and then only offers what it finds, written as a line, never using it unasked.

  `## Accounts` lines are facts the tools act on, so they belong in an `AGENTS` document or a skill, not in your [memory]({{< relref "../how-it-works/memory" >}}), which the tools' own model calls never see.

A section on XSLT style (e.g. how variables and templates are named, and when to use an `xsl:map`) is followed through the style of the plans the agent generates XSLTs from, so its generated XSLTs follow it without hand edits.

The agent also follows how your environment's pipelines already write common elements: shared templates that two or more of your event (or indexing) pipelines call are used in its new XSLTs in the same way, and it warns when an XSLT doesn't call one.


### What the Tools Read Exactly

The tools apply these sections themselves: `## Fields`, `## Required imports`, `## Component templates`, `## Documentation`, `## Event types`, `## Sources`, `## Exclusions`, `## Fields to keep`, `## Accounts` and `## Characterise`, and `## Ignore` (the folders searches leave out).
Each is read as a heading of its own (at any level) and its `- key: value` bullets, up to the next heading.
Only the first section of each name is read.

A bullet whose key the tools don't know, a field that no index there has, or a field line under another heading (e.g. `## Notes`) is left out without a word.
Everything else in a document, including prose in those sections, guides the agent only, and can be written however you like.

A `## Scoring` section belongs in a [skill]({{< relref "../ask-stroom-ai/skills#scoring" >}}), not an `AGENTS` document, and one in an `AGENTS` document isn't read.


### Checking Standing Instructions

As the tools leave out without a word what they can't apply, a slip in an `AGENTS` document can go unnoticed.
Ask the agent to check the documents that apply in a folder, e.g. _"Check the standing instructions for /Feeds/Acme"_, or a draft you have written.
It reports, each with its fix:

* **Problems**: what the tools can't apply as written, such as an unknown key or stage, a misspelt field (fixed to the closest one an index there has), field lines under another heading, a heading such as `## Field names` that nearly names a section the tools read, a section given twice, or the same key given twice with different fields.
  It also points out an `## Accounts` line that isn't one of its forms (the fix gives the forms), an `identity:` line whose index can't be found or is one of several of that name (the fix gives its uuid), a `## Characterise` line with an unknown operation or role or a field no index there has, a `## Fields to keep` line with more than 10 fields or fields the index doesn't have, and a `## Scoring` section, which belongs in a skill.
  Where the fixes apply, it gives the corrected text.
* **Suggestions**: what would work better, such as a line that a more general document gives already, a field that the index plan of a pipeline feeding the index maps differently, or an index whose user field only a field convention finds.
  An `identity:` line that finds its index without its type or uuid, or by a name the index no longer has, is offered written in full.

The checks work from facts (the documents in force and the indexes there), never from guesses.


### Suggesting Standing Instructions

Choices you make again and again in the chat, such as how a field is mapped or what a feed is called, are lost when each chat ends.
The agent can suggest writing them down as standing instructions, so the next build follows them without asking.

It does so in the Ask Stroom AI chat only, at two points:

* **When you ask**, e.g. _"Suggest standing instructions for /Feeds/Acme from my recent chats"_.
* **After a build is promoted**: once you have what you need about the promotion, the agent looks for repeated choices and, if it finds any, offers once to propose them for the feed's folder.
  It doesn't offer if it finds none, or if the folder's `AGENTS` document says them already.

The agent works from your own chats only:

1. It reads your chats from the last 90 days (up to the 200 most recent), and gathers the answers you gave its forms, grouped by question, and what you wrote yourself.
   A choice made the same way in two or more chats, and never another way, is _repeated_; one made different ways is _mixed_, and is not a rule.
1. It drafts rules only from repeated choices, or from what you said you always want, citing the chats each comes from.
   It reads the folder's `AGENTS` documents first, so nothing is said twice.
   A preference that is yours alone goes in your [memory]({{< relref "../how-it-works/memory" >}}) instead, as it isn't a rule for everyone working in the folder.
1. It proposes the rules for a folder as a diff, with a summary of what they do and why, and a _Review and apply_ button.
   Nothing changes until you apply it, and you can leave out any part of it.

What applying does depends on the folder:

* **A folder with an `AGENTS` document**: the change is applied to the document's editor, unsaved, for you to check and save, which needs Edit permission on it.
* **A folder without one**: applying creates the `AGENTS` document in the folder, with the parts you kept, and saves it, which needs Create permission in the folder.
  If someone has created one since the proposal was made, applying is refused, and you can ask for the change to be proposed to that document instead.

Every proposal is checked as [Checking Standing Instructions](#checking-standing-instructions) describes, and what the tools couldn't apply (e.g. a misspelt stage such as `indexng`) is pointed out with it, so it can be corrected before you apply it.

The agent can also draft a `## Fields` section for you, e.g. _"Write the Fields lines for /Feeds/Endpoint: the user is in user.name"_.
It works from what you said, the indexes in the folder and the plans of the pipelines feeding them, the documents already in force and the field conventions, and asks you only where those differ or where it finds nothing for a key you asked for.
The lines are merged into the folder's `AGENTS` document and proposed in the same way.
Creating or changing an `AGENTS` document is recorded in the audit log, as any other document change is.

Two settings, under `stroom.ai.instructionSuggestions`, control what counts as a repeated choice:

Setting | Default | What it does
-- | -- | --
`evidenceWindow` | `90d` | How far back a user's chats are read. Chats already deleted by `stroom.ai.chatRetention` aren't read.
`minChats` | `2` | How many chats must make a choice the same way, and none another way, before it is suggested as a rule.


## Guides for the Agent

The agent also works from built-in guides on XSLT, translation mappings, the event-logging schema, Data Splitter, JSON input, reference data, indexing, CEF, documentation, standing instructions and visualisations, which MCP clients can read too (`stroom://guide/<name>`).
