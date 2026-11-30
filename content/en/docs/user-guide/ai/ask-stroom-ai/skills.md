---
title: "Skills"
linkTitle: "Skills"
weight: 28
date: 2026-11-26
tags:
  - ai
description: >
  Saving a way of doing one kind of work (a hunt, a timeline, a review) as a skill, so the agent can do it again with new values, and finding, running, checking and changing skills.
---

A _skill_ is how to do one kind of work, such as a hunt, an activity timeline or a review of a person's activity, saved so that the agent (or an analyst) can do it again with new values.
Where [standing instructions]({{< relref "../pipeline-admin/configuration#standing-instructions-agents-documents" >}}) hold your rules and the built-in guides hold facts, skills hold procedures.

You can save a skill from a chat that did the work, start one from a built-in template, or write one by hand.
Once saved, a skill can be run by name with its parameters, e.g. `/skill:user-activity-timeline user=alex.chen days=1`, or chosen by the agent when your question matches it.


## Where Skills are Kept

Skills are Markdown, kept in {{< stroom-doc "Documentation" >}} documents named `SKILLS`, one in a folder.
A `SKILLS` document holds any number of skills, each under a `#` heading of its own.
Only the name makes a skills document: a Documentation document with any other name is never read for skills.

{{< stroom-tree "System" >}}
  {{< stroom-tree "Security" >}}
    {{< stroom-tree-doc "Documentation" "SKILLS" "The security team's skills" >}}
    {{< stroom-tree "Insider Risk" >}}
      {{< stroom-tree-doc "Documentation" "SKILLS" "Reviews of a person's activity" >}}
    {{< /stroom-tree >}}
  {{< /stroom-tree >}}
{{< /stroom-tree >}}

Every skill you can view is listed to the agent, with its name, folder and description, so it can choose one that fits your question.
Those in the folder of the tab you have attached, and the folders above it, are listed first.
Two skills of the same name are told apart by their folders.
A skill in a document you can't view is never listed, nor run.

Anyone who can edit a `SKILLS` document can change its skills, so set the folder's permissions accordingly.


## What a Skill Looks Like

A skill is written for people and the agent alike, in plain Markdown, by convention:

```markdown
# User activity timeline

Builds a timeline of one user's activity over a period, in time order, on each host.

## When to use
- "build a timeline of alex.chen's activity over the past 7 days"
- "what was this user doing last week?"

## Parameters
- user (required): the user's account name.
- days (default 7): how many days back from now.

## Steps
1. Build the timeline from the sources:

   ~~~json
   {"tool": "activity_timeline", "arguments": {"entity": "{user}", "timeFrom": "now()-{days}d", "timeTo": "now()"}}
   ~~~

## Output
A timeline in the chat, and a table of the activities.
```

* **The `#` heading** is the skill's name, and the first paragraph under it is its description: what the agent is shown to choose it by.
* **`## When to use`**: how people ask for it, in their own words.
  The agent matches questions against these, so give two or more.
* **`## Parameters`**: a list, each a name, then `(required)` or `(default <value>)`, and what it is.
* **`## Steps`**: numbered steps in plain language, with `{name}` where a parameter's value goes.
  Where a step uses a tool, an example call follows it in a fenced JSON block, `{"tool": "<name>", "arguments": {...}}`, with the arguments as the tool takes them (a parameter used as a value is quoted, e.g. `"{days}"`).
  In a `table` step's expression, `${name}` is a column of the table, not a parameter.
* **`## Output`**: what the result is: a table, a summary or a chart.
  The chat draws only timelines itself; any other chart belongs on a dashboard.

The steps are guidance the agent follows, not a script replayed exactly: what you ask for when you run a skill comes first.
Text in double square brackets, e.g. `[[identity index]]`, is a placeholder in a template, for your own index, field or conditions.


### Event Chains

A skill that builds an [activity timeline]({{< relref "activity-timelines" >}}) can say what its sources' events mean, beyond what the event-logging schema says, in a `## Event chains` section, a line each:

```markdown
## Event chains
- VPN Sessions: pair Tun-Ascend -> Tun-Descend by Session/Id
- Endpoint Events: Window/Focus is focus
- Endpoint Events: Heartbeat is ignore
- Door Events: Badge-In is period_start on_site
- Door Events: Badge-Out is period_end on_site
```

* `<index>: pair <start type> -> <end type> by <key path>`: an event of the first type starts a span that an event of the second type, with the same key, ends.
* `<index>: <type> is <role>`: an event type's role in a timeline, one of `active`, `idle`, `focus` (a window or application coming to the front, which starts a focus session), `open`, `close`, `action` or `ignore`, or `period_start <kind>` and `period_end <kind>` for a state such as `remote_session` or `on_site`, paired by its kind's key (optionally `by <key>`) and implying no activity (see [What Each Event Means]({{< relref "activity-timelines#what-each-event-means" >}})).
* `<index>: chain <type> -> <type> [-> <type> ...] within <window>`: a _staging chain_ of two to five event types, one after another within a window of at most 24 hours, e.g. `Endpoint Events: chain File/Read -> Archive/Create within 1h`.
  A timeline doesn't read these: a [population screen]({{< relref "compare-activity#staging-chains" >}}) run with the skill counts each person's completed chains a day as a feature of its own.
  A step written `<index>:<type>` is of that index, so a chain can span indexes, e.g. `any: chain Endpoint:File/Read -> Proxy:Upload within 1h` (on an `any` line, every step names its index).

A skill can also have an `## Exclusions` section, of event types and objects to leave out of every source it reads, and a `## Fields to keep` section, of fields read with each event and written as columns of the timeline's `events.csv` (so a later `table` step can, say, sum the bytes sent a span), each written as in an `AGENTS` document (see [Leaving Out Noise]({{< relref "activity-timelines#leaving-out-noise" >}}) and [Standing Instructions]({{< relref "../pipeline-admin/configuration#standing-instructions-agents-documents" >}})).

The timeline applies a skill's Event chains before anything else it knows, and offers to add to them what it had to work out for itself, so the skill gets better each time it is run.
Event chains are checked against the index's recent events: a chain that the data no longer bears out stops the skill from running (see [Checking a Skill](#checking-a-skill)).


### Accounts

A skill can have an `## Accounts` section, written as in an `AGENTS` document (see [Standing Instructions]({{< relref "../pipeline-admin/configuration#standing-instructions-agents-documents" >}})): naming rules for a person's other accounts, `never:`, `not linked:` and `linked:` lines, and an `identity:` line.
Timelines and comparisons run with the skill apply its lines with the `AGENTS` documents', and the skill's `identity:` line overrides the documents' for the skill's runs.


### Characterise

A skill that builds a timeline can have a `## Characterise` section, saying how the site's fields are used when the timeline works out what the person was working on:

```markdown
## Characterise
- ignore: url.query
- transform url.original: query names only; mask tokens
- transform EventDetail/*/Action: replace /^ScreenLock$/ with Lock screen
- by event type Window/Focus: title window.title, application process.name
```

* `use: <field>, <field>`: the only fields of an event the model is given.
* `ignore: <field>, <field>`: fields never given to the model, e.g. a query string that may carry secrets.
* `transform <field>: <operation>; <operation>`: the field's value changed before it is given, the operations in order: `query names only` (a URL's query keeps its parameters' names and drops their values), `mask tokens [<n>]` (runs of at least n characters, 24 by default, mixing letters and digits, such as session tokens, shown as `<token>`), `cut middle <n>`, `lowercase`, and `replace /<regex>/ with <text>`.
  A transform changes the labels of the timeline's events and spans too, so a site can fix its own words; an Events XML Action is named by its path, `EventDetail/<element>/Action` or `EventDetail/*/Action`.
* `by event type <type>: <role> <field>, ...`: for events of a type, the fields read for each role, one of `application`, `title`, `object` and `text`, or `action`, the verb the type's event labels lead with.

The section shapes only what the model is given and how alike items are grouped, never the timeline's tables or evidence.
An `AGENTS` document can have the same section; a skill's line of each kind overrides the documents', except `ignore` lines, which are joined: a skill can add to the fields ignored, but never take one away.
The timeline's result names the lines that shaped it.


### Scoring

A skill that compares activity can have a `## Scoring` section, saying what [`compare_activity`]({{< relref "compare-activity#scoring-profiles" >}}) scores and how it ranks people when the skill runs, a line each:

```markdown
## Scoring
- features: volume, novelty, rhythm
- threshold: 4.5
- weight novelty: 2
- working hours: Mon-Fri 08:30-17:30
- extra: EventType:Print
```

Line | What it does
-- | --
`features: <group>, ...` | The groups of features scored: `volume`, `rhythm`, `breadth`, `novelty`, `peers`, `periods`, `location`, `access` and `targets`. Without it, all of them.
`weight <group>: <n>` | How much a group's findings count when ranking.
`threshold: <z>` | The robust z-score a finding must reach, 3.5 by default and never below 2.5.
`window: <n> days against <m>` | The window, the last n days of m days in all (the window and its baseline together).
`extra: <field>:<value>` | A daily count of the events with that value, scored as volume.
`working hours: <days> <from>-<to>` | Adds a daily feature, the person's events outside these hours in the request's time zone, scored as rhythm. Several lines may be given. A time not on the hour, e.g. `08:30`, is counted to the minute.
`exception: <from>..<to>: <reason>` | Days not scored, e.g. `2026-09-01..2026-09-05: approved data migration`.
`rank: top <n> features` or `rank: any over <z>` | How people are ranked in a screen: by the sum of their findings in their n largest different features (3 by default), or in every feature whose weighted score reaches z, those with none not ranked.
`peers: <field>` | The field that groups people into peers.

The checks made before scoring (leave, gaps in the data, quiet runs, source-wide and population-wide changes, coverage and the excluded patterns) always apply: a line that would turn one off is a problem, and is left out.
Each `compare_activity` step of the skill must name the skill (`"skill": "<its name>"`), or it scores under the default.
A `## Scoring` section belongs in a skill only: one in an `AGENTS` document is a problem, and isn't read.


### Findings

A skill's indicators are written to a file named `skill-findings.csv`, a row an indicator, with exactly these columns:

Column | What it holds
-- | --
`indicator` | What was found, e.g. `removable_media_write`.
`person` | The person.
`time`, `end` | When.
`source` | The index it was found in.
`evidence` | The events it rests on, as `StreamId:EventId`, separated by `;`, at most 50. Never empty: a finding of an absence cites the person's timeline, e.g. `timeline:/outputs/timelines/alex.chen`.
`why` | One line saying why it is an indicator.
`confidence` | `high`, `medium` or `low`.
`skill` | The skill that found it.

Findings are indicators for an analyst to weigh, never a verdict or a score, so there is no column for one.
A file of this name that doesn't keep to the columns is refused when it is written, with what is wrong.
A finding citing an event of an incomplete timeline is written at most `medium`, its `why` naming what is missing.
Findings can be added to a case as [annotations]({{< relref "annotations" >}}).


### History

A `SKILLS` document starts with YAML front matter: `stroom: skills`, and `history`, a list of the changes made to it.

```yaml
---
stroom: skills
history:
  - version: 1
    date: "2026-11-20"
    author: "alex.chen"
    how: agent
    skill: "User activity timeline"
    change: "Created"
    body: "3f9c0d2a71be"
---
```

Each entry says which skill changed, what the change was, who made it, and `how`: `agent` for a change proposed in the chat, `user` for an edit by hand.
`body` is a short hash of the document's text as the change left it, so an edit by hand since then shows.
The agent writes the history when it proposes a change; don't write it by hand.
It is shown in Stroom as YAML text.


## Finding and Running Skills

* **In your own words**: Ask as you normally would, e.g. _"Build a timeline of alex.chen's activity over the past 7 days"_.
  If a skill's description or _When to use_ fits, the agent reads it and follows its steps.
* **Searching**: _"Which skills do we have for leavers?"_, or the `/skills [words]` command, which lists the skills you can read (those matching the words, if you give any) with the command that runs each.
* **By name**: Each skill is a command of its own, `/skill:<name>`, listed when you type `/skill:`, with its parameters.
  Give its parameters as `name=value` pairs, e.g. `/skill:user-activity-timeline user=alex.chen days=1`.
  Any required parameter you leave out is asked in a form, and parameters you leave out that have a default take it.

Before a skill read by name is run, it is checked (see [Checking a Skill](#checking-a-skill)).
A skill with a problem that means it can't work as written, such as an index that has been renamed or a tool that has changed, isn't run: the agent tells you what is broken, with the likely replacement where there is an obvious one.
It doesn't run the steps against something else in its place, even an index like the missing one.
If you can edit the skill's `SKILLS` document, it offers to propose the fix, or the skill's removal; if you can't, it tells you that the document's owner or editors can fix it.
Problems that don't stop the steps working (an edit by hand since the last history entry, a parameter listed but not used, no description) are pointed out, and the skill is run.


### Running a Skill for Several People

Ask for a skill to be run for each of a list of people, or for the people in a table's column, e.g. _"Run the removable media skill for the top 10 in people-ranked.csv"_ after a [population screen]({{< relref "compare-activity#screening-everyone" >}}).
Each person is given the skill's person parameter, and the skill's other parameters are the same for everyone.

How a skill is run depends on its steps:

* **By code**: Where every numbered step has an explicit example call, the calls are made as written for each person, at most 25 people at a time.
* **By the model**: Where a step has no call, e.g. _"Judge whether the uploads went to a personal account"_, the calls are made by code, then a model applies the judgement steps to each person's results alone, outside the chat, at most 10 people at a time.
  Each judgement must cite its evidence: an event, or for a finding of an absence, the person's timeline.
  Its findings are checked in code, and each judgement is recorded in the audit log with the skill, the person, the model and the outcome.

Only calls that read are made, each as if you had asked for it, under your [tool policies]({{< relref "../agent-tools/tool-policies" >}}) and consent rules, and audited.
A step that would change something, even writing a file to the workspace, is refused before anything is run, so a skill run this way writes its findings with a `table` step.
[Checking a skill](#checking-a-skill) says whether, and how, it can be run per person.

The cost is put to you first, in a form: **Run it**, or **Don't run it**.
Each person's run is kept in a folder of its own under `/outputs/skill-runs/<skill>-<time>/`, and once everyone has run, their findings are gathered into one `skill-findings.csv` there, with a `summary.csv` of a row a person (ran, refused or failed, and their findings).
A refused step stops the run at that person.
Stop the run with the chat's **Stop** button, and the summary is still written, naming the people not reached; nothing is gathered.


## Saving a Skill

Ask the agent to save what it has just done, e.g. _"Save this as a skill"_, or to write one from a description, e.g. _"Write a skill that finds who of a group visited a site"_.

1. **Draft**: The agent drafts the skill from the tool calls of the chat (leaving out those that only looked around), or from your description.
   A form asks you what only you know: its name, how people would ask for it, which of the values used should be parameters, and where its results go.
1. **Trial** (optional, recommended): The draft is run once, on values you give, before it is saved, so you can see that it works.
   The draft is kept in the chat's [workspace]({{< relref "../how-it-works/workspaces" >}}) at `/outputs/skills/<name>.md`, and its result is shown before the button to save it.
1. **Propose**: The skill is checked, and its problems said, then proposed as a diff with a summary of the change and a _Review and apply_ button.
   Nothing changes until you apply it:
   * **A folder with a `SKILLS` document**: the change is put in the document's editor, unsaved, for you to check and save, which needs Edit permission on it.
     A skill of the same name is replaced; any other is added.
     Applying is refused if the document has been saved with other text since the proposal was made.
   * **A folder without one**: applying creates the `SKILLS` document in the folder and saves it, which needs Create permission in the folder.

If you couldn't apply the change (you can't edit the `SKILLS` document, or create one in the folder), the agent doesn't offer a button: it tells you so, and gives you the diff to pass on to someone who can, such as the folder's owner or an administrator.

The agent can also propose removing a skill, or a change to an existing one, e.g. _"Add a host parameter to the user activity timeline skill"_, in the same way.


### Undoing a Change

_"Undo the last skill change"_ proposes the reverse of the latest change made with the agent in the chat that you applied and saved, with a history entry saying which version it undid.
It is refused if the change wasn't saved, or if the document has been saved with other text since.


### Edits by Hand

You can edit a `SKILLS` document yourself, as any other Documentation document.
An edit by hand since the last history entry is pointed out when the skill is checked or run; ask the agent to record it (_"Record my edit to the skills"_), which adds a history entry with `how: user` and the document's last editor as its author.


## Checking a Skill

The agent checks a skill when it reads one, when it proposes one, and when you ask, e.g. _"Check the skills in /Security"_.
Each finding comes with its fix.

Problems (what stops the skill working as written):

* No description, or no steps.
* A parameter used in the steps but not listed, or listed and not used.
* A template placeholder (`[[...]]`) left unfilled.
* An example call that can't be read, names a tool that doesn't exist (the nearest name is offered) or that your tool policies don't allow, or whose arguments don't fit the tool.
* A data source that doesn't exist or that you can't use, or a field it doesn't have.
* An Event chains line that isn't written as one, names an index you can't use, or that the index's last 7 days of events contradict (an event type not seen, a pair's key not held, or a pair that no longer alternates).
* A staging chain line in a skill with no `compare_activity` step naming the skill, as only a screen run with the skill counts chains; a chain across indexes has each step's index checked.
* A `## Scoring` line the tools can't read, a threshold below 2.5, or a line that would turn off a check made before scoring.
* An `## Accounts` line that isn't one of its forms, or an `identity:` line whose index can't be found, or is one of several of that name (the fix gives its uuid); an index found by its name alone is offered written in full, as a suggestion.
* A `## Characterise` line that isn't one of its forms, or names a field the indexes of the skill's timeline steps don't have.
* A `## Fields to keep` line naming more than 10 fields, or fields the index doesn't have.
* A step writing `skill-findings.csv` without exactly its columns, or whose evidence is lost on the way (e.g. a group by that drops the events' StreamId and EventId), or an output naming the file that no step writes.
* A step naming a timeline view, table or column by the name an older Stroom gave it.
* An edit by hand since the latest history entry, or front matter that can't be read.

Suggestions (what would make it better):

* A vague step, naming no tool and giving no call (the tool that fits it best is proposed).
* A date or time written in, or a value that the _When to use_ phrasings ask about, that should be a parameter.
* A chart in the chat other than a timeline.
* A thin _When to use_ (fewer than two phrasings).
* A near-duplicate of another skill.
* A timeline skill whose runs have to read events' XML, or trace their streams, for something its sources' indexes don't map: name the field in the skill, add a `## Fields` line to the index's `AGENTS` document, or map it in the index's plan.
* A skill offered to the agent often but never chosen, or asked for by name when it wasn't offered.

A draft of a change to a saved skill is checked against the skill it replaces, so the draft isn't taken for a near-duplicate of itself.

The check also says how the skill would be [run for several people](#running-a-skill-for-several-people): by code, by the model (naming the judgement steps), or not at all, and why (e.g. a step's call can't be read, a placeholder is left unfilled, a `{name}` isn't a parameter, or no step makes a call).


## Built-in Templates

The agent has templates to start a skill from, e.g. _"Start a skill from the leaver review template"_.
Each is a procedure with `[[...]]` placeholders for your own sources, fields and conditions, which the agent fills in with you before the skill is proposed.

Template | What it does
-- | --
User activity timeline | One user's activity over a period, in time order, across the sources: what they did on each host, what they were working on, the gaps when they were idle, and events missing from the sources (see [Activity timelines]({{< relref "activity-timelines" >}})).
X then Y by the same entity | Where one user or host did one thing and then another within a time, across one or two sources, e.g. a device plugged in, then a file copied to it.
Who of a group did X | Which members of a group (a team or department), from an identity source, did something in a period, from an activity source.
Leaver review | A person's activity in the days before they leave, against their own past and their peers', for indicators of data being taken (wider access, bulk transfers, new destinations, activity out of hours, acts in a sequence), and, apart, what was done to their accounts.
Privileged user review | An administrator's privileged activity against their own past and their peers': sessions out of hours, tools never used before, hosts reached for the first time and acts in a sequence, and, apart, what was done to their accounts.
Alert triage | How the day of an alert about a person compares with their own same weekdays, what they did in the hours around it, and what was done to their account, so an analyst can weigh whether it is unusual for them.
Activity comparison | One person's recent activity against their own past (volume, hours, breadth and new values, with change points and drifts): a general starting point for "is this person unusual?".
Removable media | A device attached and then written to within a window, on a device that isn't one of the site's approved ones, and, against the person's own baseline, the volume written, devices never seen before and copying outside working hours.
External email | Each day's email with attachments to domains outside the organisation and its partners, personal webmail apart, and, against the person's own baseline, bursts of mail, recipient domains never used before and mail outside working hours.
Print volume | Each day's printing outside working hours past a number of pages, with the repositories the documents came from, and, against the person's own baseline and their peers', the pages printed, repositories they don't usually reach and printing outside working hours.

The reviews and comparisons give indicators with their evidence, for an analyst to weigh, never a conclusion about the person.
The leaver review and activity comparison templates have an empty [`## Scoring`](#scoring) section, scoring as the default until you add lines.
The removable media, external email and print volume templates have scoring lines of their own (with placeholders for your event types and working hours), the first two staging chains, and all three write their findings to `skill-findings.csv`, so each can be run for one person, [for several](#running-a-skill-for-several-people), or for everyone as a population screen.

{{< note >}}
The tools a skill uses are offered according to your [tool policies]({{< relref "../agent-tools/tool-policies" >}}), so a skill that uses a tool you aren't allowed can't be run by you.
{{< /note >}}
