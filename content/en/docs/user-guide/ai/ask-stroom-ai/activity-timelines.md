---
title: "Activity timelines"
linkTitle: "Activity timelines"
weight: 26
date: 2026-11-26
tags:
  - ai
  - search
  - dashboard
description: >
  Building a user's activity timeline across several sources, drawing it in the chat, finding the themes and tasks it is made of, and putting it on a dashboard.
---

The agent can build one user's activity timeline for a period from several sources at once, e.g. _"What was sam.patel doing last Tuesday?"_, _"Show me a timeline of alex.chen's activity this week, across the endpoint and proxy logs"_ or _"What was done to sam.patel's account in the days before they left?"_.
It reads each source's events for that user, works out in code when they were active, what they were using and for how long, and gives you the timeline as tables, which it can draw in the chat or put on a dashboard.

A timeline has four tiers, from the broadest:

Tier | What it is | For example
-- | -- | --
Themes | What the user was working on. | _"Draft the Q3 budget"_
Tasks | The groups of related activities, and the runs of messages or commands, within a theme. | _"Review supplier quotes"_
Activities | The finest spans of time, each with a start and an end: a window in focus, a process running, a session, or a burst of actions. | _"View/Edit Q3 budget.xlsx (12 events)"_
Events | The events in Stroom that the activities are made of, one per event. | _"Save Q3 budget.xlsx"_

Unless you ask for something else, the agent finds the themes and tasks and draws them in the chat as one chart, which you can open out down to the activities and their events.

The timeline is built from {{< stroom-doc "ElasticIndex" >}} sources only, and is offered only to a user who can use an Elastic Index.
Each source is read as you, with your permissions, and each read is audited as a search.

To see how a person's activity compares with their usual activity, rather than what they did, see [Comparing a person's activity]({{< relref "compare-activity" >}}).


## Whose Activity

You can name the user in any of these ways:

* **A logon id**, e.g. `alex.chen`, as the sources hold it.
  It is matched exactly.
* **Several logon ids** of one person, e.g. `alex.chen`, `CORP\achen` and `adm-achen`, where sources write them differently or the person has more than one account.
  They are read together, and the result counts each account's events.
* **A person id**, the id that processing decorates each event with, the same for all of a person's accounts.
  Each source is read by its person field; a source with no person field falls back to the logon ids you gave.

Each source says whether it was read by person id or by logon id.
Where a source holds none of the logon ids, but does hold a close variant (with the domain added or removed, or in another case), the agent tells you, and never merges it without asking you.

A logon id written in other forms in some sources (e.g. `CORP\achen` in one and `achen` in another) can also be matched in those forms when you ask, e.g. _"Include the logon id with its domain too"_.
This is slower, as every event in the period is checked, so a person id or the exact logon ids are better where you have them.


### Other Accounts

In a source read by logon id, the person may also act under other accounts, such as an admin account `alex.chen_a`.
Before reading, the agent looks in each such source for:

* Accounts holding the person's logon id (e.g. `alex.chen` in `alex.chen_a`).
* Accounts the person ran as, where a `## Fields` `run as:` line names the field that says so.
* Accounts an `## Accounts` section of a skill or `AGENTS` document links to the person, or that you name in the chat.

These are read with the person's own events, and each is then decided, by the first of these that settles it:

1. Your word in the chat, e.g. _"alex.chen_a is theirs"_, kept for the chat.
1. The `## Accounts` rules and the site's identity source, if it has one (an index tying each person id to the accounts they hold).
1. What the accounts did: an elevation naming both accounts, or the two used on the same host within 15 minutes on two or more days.

A name match alone never links an account: one nothing settles is put to you in a form (up to ten at a time).
A linked account's events are drawn in lanes of their own, labelled by the account, e.g. `ws-01 (alex.chen_a)`, and the rest are left out.
Each decision names the rule, source or evidence that made it.
A logon id you give in the request that a rule or the identity source links to the person is reported, and drawn, as a linked account too.

See [Standing instructions]({{< relref "../pipeline-admin/configuration#standing-instructions-agents-documents" >}}) for how `## Accounts` sections and identity sources are written, and [Comparing a person's activity]({{< relref "compare-activity#other-accounts" >}}) for how a comparison uses the same links.


## Choosing the Sources

You can name the sources in your question (index names will do), or ask for all of them.
If you don't, the agent starts from what is attached to the chat:

* **A table attached with your latest question** (e.g. a dashboard's table, or a query's results): its query, read under its conditions, so the timeline reads only what the table's query finds.
  A table attached with an earlier question isn't used.
* **An attached dashboard**: its data sources.

Where both are attached, the table is used.
A table the timeline can't use (e.g. one of a kind of data source it can't read) is passed over, and the agent says why.

In the chat, the agent asks you which sources to read in a form:

* With a table or dashboard attached, its query or sources (the default), every supported source, or your own words.
* Without one, every supported source (the default), or your own words.

The form offers only the indexes holding documents in the period (or, where you give no period, at any time).
Indexes holding none, and indexes that can't be checked (e.g. an unreachable cluster), are left out.
If none of the indexes you can use holds documents, the agent says so without a form.

Your words (e.g. _"the endpoint and VPN logs"_) are matched to each Elastic Index's name and documentation, and the matches are shown for you to confirm.

You are asked once a chat for each person: your answer is kept for the chat, and the person's later timelines in it read the same sources without asking (every supported source is checked again over each timeline's period).
Name other sources in a question to read those instead, or start a new chat to be asked again.

Where the agent can't ask you (e.g. from an MCP client), it reads the sources an `AGENTS` document at the top of the Explorer tree names in a `## Sources` section:

```markdown
## Sources
- timeline: Endpoint Events, Proxy Events, VPN Events
```

Without one, it reads every Elastic Index holding the user's events in the period, and if there are more than ten, it is asked to choose.
See [Standing instructions]({{< relref "../pipeline-admin/configuration#standing-instructions-agents-documents" >}}) for `AGENTS` documents.

Where two Elastic Index documents point at the same indices on the cluster (e.g. one at an alias and one at the indices behind it), only the wider is read, and the other is listed as read once there.
Where they only partly overlap, both are read, and each event is still counted once.

A source that holds none of the user's events, or that can't be read, is left out with why, and the others are read.


## The Period

The period is the one you ask for, e.g. _"last Tuesday"_ or _"from 2026-10-20 to 2026-10-26"_.
A date alone is a whole day in your time zone, and an end date is included, so _"from 2026-10-20 to 2026-10-26"_ is seven whole days.

Where you give no period, the timeline covers the last 7 days.
If those hold none of the user's events, but a source holds them at other times, it covers the 7 days up to the user's latest event instead, and says so.
With a table attached, its time range is the period, but only where its query is what is read.
A period you name is never moved.

A timeline covers at most 30 days unless you agree to more.
Asked for a longer one, the agent asks in a form which period it should cover: all of it, the 30 days ending on its last day, or neither.
Where no form can be shown, a period of more than 30 days is refused, and the most recent 30 days are offered.
A period of more than 90 days is always refused, and the most recent 90 days are offered.

Where none of the sources holds the user's events in the period, the agent says so, with each source's first and last events and count, and the 7, 30 and 90 days of the user's activity up to their last event, so you can move the period.
"The last 30 days of their activity" end at their last event, not today.

Every timeline names the period before it and the period after it, of the same length (the next never past now), so you can ask for the _"previous period"_ or the _"next period"_.


## How Each Source is Read

For each source, the agent needs to know which fields hold the user, the person, the host, the application, the window title, the object acted on and the type of event.
Each field is found once for each index, from the first of these that names it:

1. Your question, e.g. _"the user is in Initiator.Id"_.
1. The `## Fields` section of the `AGENTS` documents that apply, e.g. `- user: Initiator.Id, user.name` or `- person: user.id`.
1. The index plans of the pipelines that feed the index.
1. The index's documentation.
1. The field conventions (e.g. `user.name` for Elastic Common Schema).

Where nothing names the user field, the agent asks you in a form, and offers a `## Fields` line for you to add, so the next timeline needn't ask.
Where nothing names a field, the result suggests the index's fields whose names fit (e.g. _event type (maybe EventCode)_), but never uses them unasked.
If a later timeline in the same chat still finds no user or event type field, it asks you for them in one form, keeps your answer for the chat, and offers it as a `## Fields` line.
The user and the time of each event always come from the index.

Each source is read once, in one scan of the user's events in the period.
An event that is in two sources, or has been reprocessed, is counted once.
Where the pipelines feeding one index map a field differently, each event is read by its own pipeline's mapping.

While the timeline is built, the chat shows what it is doing (e.g. removing duplicates, classifying the event types, building the sessions and spans, writing the tables), and the model calls made as each ends (e.g. _3 of 12 model calls done_).
**Stop** stops the timeline at any point, and no table is written until all of them are made, so a stopped timeline leaves no half-written tables.


### What Each Event Means

Each type of event is given a role in the timeline:

Role | What it means | For example
-- | -- | --
Active | The user became active. | A logon, a screen unlock.
Idle | The user stopped being active. | A logoff, a screen lock.
Focus | A window or application came to the front. | A window focus event from an endpoint agent.
Open and close | Something started and ended. | A process starting and ending.
Action | Something the user did. | A file read, a web request, an email sent.
Period start and end | A state the user was in started or ended, saying nothing of whether they were active. | A VPN or remote desktop connect and disconnect, a door entered and left, a USB device inserted and removed.
Ignore | Left out of the timeline. | Housekeeping events.

A focus, open, close or action shows that the user was active at that moment.
An active or idle event marks the user active, or idle, from then on.
A period's start or end says nothing of whether the user was active.

A period role has a kind, a short name such as `remote_session`, `on_site`, `elevated`, `device_attached` or `call` (or one of your own), and optionally the key its start and end are paired by, e.g. `period_start on_site by Site, Zone`.
The well-known kinds each have a default key, e.g. a remote session's host or session id.
An `Authenticate` `Connect` or `Reconnect` starts a remote session, and a `Disconnect` ends it.

A type's role is decided once for each type, never event by event, from the first of these that gives one:

1. Your question (e.g. _"treat code 4801 as an unlock"_), or the [skill]({{< relref "skills" >}}) being run.
1. The event types catalogued for the translation that produced the event's stream, when it was built with the agent.
1. The `## Event types` section of the `AGENTS` documents that apply, e.g. `- 4800: idle`.
1. The event-logging schema's element and action:

   Element and action | Role
   -- | --
   `Authenticate` `Logon` or `ScreenUnlock` | Active
   `Authenticate` `Logoff` or `ScreenLock` | Idle
   `Authenticate` `Connect` or `Reconnect` | Period start, of a remote session
   `Authenticate` `Disconnect` | Period end, of a remote session
   `Process` `Execute` or `Startup` | Open
   `Process` `Terminate` or `Shutdown` | Close
   Any other element but `Unknown` (e.g. `View`, `Create`, `Send`, `Network`) | Action, of that kind

   The element and action are read from the index's fields where it holds them, else from the event's own XML.
   An `Unknown` event, or an `Authenticate` or `Process` with any other action, isn't settled by the schema.
   No element of the schema says a window gained focus, so the schema never gives the focus role.
1. The source's own event code, for a source whose events have no element to go by.

Where your question or a skill replaces a period start or end that the schema, the catalogue or an `AGENTS` document gives, the result says so, naming the types and the kind of period no longer made.

Where the index holds an event code but not the event's element, the XML of a few of each code's events is read, and the code is given the schema's role for its events' most common element and action, applied to all its events.
Where there is no XML to go by either (none was written, or it has been removed by data retention), the codes and their counts are given to the model once, outside the conversation, to say what each means to a timeline.
Its answer is checked, and shown to you in a form to confirm before it is used.
The codes' roles are kept for that index, so they aren't asked again, and are offered as `## Event types` lines for an `AGENTS` document.
Where the model classifies a code as starting or ending a period, it can name up to three of the index's fields as the period's key, and those fields are read for the source so its periods are paired by them.
Where no model can be asked (e.g. from an MCP client that can't lend its model), the source's codes are given to the calling model to classify and call again with.

An event that none of these classifies is still shown, as an action of its source.

The focus role has to come from your question, a skill, the catalogue, an `AGENTS` document, or the model's classification of a source's codes.
Without it, a source has no focus sessions: its events are attached to pairs, spans by a key and activity periods instead, which show when the user was active but not what had their attention.
A window losing focus needs no role of its own: give it `ignore`, as the next focus ends the session.

Where nearly all of a source's focus, open and close events have no application, the result says so once, with how to add one: in the source's catalogue, or as an index field named in a `## Fields` `application:` line.
Until then, its sessions are told apart by their window titles.

Reading an event's XML needs the _Data - View_ permission, and is audited as a stream viewed.
The result names the XML paths it had to read, which you can add to the index's plan so that the next timeline reads them from the index instead.
What each event's XML gave (its classification and the values read from it, never the XML itself) is kept with the chat, for up to 25,000 events and 4 MiB, so building the timeline again, or for a longer period, reads the XML only of events it hasn't seen before.


## What the Timeline Holds

The timeline's activities are spans of time, each in a lane (see [Lanes](#lanes)):

* **Focus sessions**: Where a source records window focus, an application's time in front, from its focus to the next focus, an idle event, or 30 minutes with no event of any source on that host (the idle cap).
  An active event (e.g. a screen unlock) resumes the application that had focus before.
  Only a focus starts a session.
* **Pairs**: From a start to its end with the same key, e.g. a process from its start to its end (by its process id), a logon to its logoff, or a screen lock to its unlock.
  Besides the schema's pairs, the agent finds pairs in the user's own events: two types that alternate for the same key (e.g. a session id) nearly every time, in about equal numbers.
  Pairs that only nearly fit are listed for you to confirm, not used.
* **Spans by a key**: The user's events sharing a session-like value (e.g. a VPN session id), from the first to the last, split where the user is idle past the cap.
  You can also ask for spans by another key, e.g. _"group the proxy events by destination domain"_.
* **Activity periods**: The user's actions that are in no session or pair, grouped while they are close in time and on the same application or place (e.g. a web site's domain).
  They show when the user was active in a source, not what had focus.

Each action is attached to the session, pair or activity period it falls in.
Each event is labelled in the imperative, by what was done and what it was done to, e.g. _"View Q3 board report"_ or _"Execute OUTLOOK.EXE"_.
Each span is labelled by its commonest actions and what they were done to, with its count of events, e.g. _"View/Download Finance portal (5 events)"_.
The result also gives the user's active time each day, by host and application, and the time each window was open.

* **Periods**: A state the user was in, from a period's start to its end of the same kind and key, across hosts and sources (e.g. entering a site by one door and leaving by another).
  Periods are worked out beside the sessions and take no part in them: a remote session doesn't make the user active.
  A start with no end is marked _end not seen_, and an end with no start _start not seen_.
  Each period is drawn as a band in a lane of its kind (e.g. _remote session_).
  Where the model characterises the timeline, it also words each period (e.g. _"remote session to host01"_), and the themes are described with the periods they happened in (e.g. _"Finance proposal, during a remote session on host01"_).

You can change the idle cap, e.g. _"treat 10 minutes with nothing as idle"_ (from 1 minute to 24 hours).
An administrator sets the default with `stroom.ai.workspace.timelineIdleCap`.


### Lanes

The chart of the themes and tasks has a lane for each day, or for each week where the period is longer than 7 days.
You can ask instead for a lane for each theme, for each host, or for one continuous lane (_"combined"_), where a theme crossing midnight is one bar.

The chart of the spans has a lane for each host (else the source) by default, and you can choose others, e.g. _"Show the spans by account"_:

Lanes | What each lane is
-- | --
Host | A host, else the source (the default).
Source | A source.
Account | An account: the person's logon accounts, including any linked ones, across hosts. A source read by person id shows the account each event was made under, so an admin account is a lane of its own.
Combined | One continuous lane, each bar's label naming its host, source and account.
A pair, e.g. host and account | Both, e.g. `ws-01 / alex.chen_a`.
Any field | An index field's values, read in the same scan, or a value from each event's XML (which reads each event's XML, so the agent asks first).

The spans are always worked out by host: the lanes only say where each span is drawn, from its own events' values.
Where a span's events hold several values of a lane's field, the span is drawn in each value's lane.

Where the spans' default lanes are one lane (or one lane holds nearly all the spans) and you didn't choose any, the agent asks you in a form how to lay them out, recommending the lanes that fit best (e.g. by account, where the person has linked accounts, or by application), each with how many values and events it covers.
Every result names the lanes it drew and the ones it recommends, e.g. lanes by host, as one lane, with application recommended (4 values, 98% of events).
The lanes are kept with the timeline, so its dashboard draws the same.


### Leaving Out Noise

Before any span is made or the model is called, the agent looks for event types that are noise, e.g. a background service polling a site at regular intervals, the same event on many hosts at once, or requests made under a service account.
A pattern is only proposed as noise where it is a sizeable part of the timeline (at least 30 events and 5% of them) and has two kinds of signal, one of them saying its events are alike or not the person's: a high rate or regular timing alone is never enough.
The agent proposes leaving them out in a form, all ticked, and you untick any to keep.

Your answer is kept for the chat, so the chat's later timelines leave the same noise out without asking; another chat asks afresh.
The result says what was left out and how many events.
Where the agent can't ask you (e.g. from an MCP client), the noise is listed in the result instead, not left out.

To leave something out of everyone's timelines, add it to an `## Exclusions` section of the `AGENTS` document where the index is, as an event type and an object, exact or a prefix ending in `*`:

```markdown
## Exclusions
- web.get: https://telemetry.example.net/*
```

The same section in a [skill]({{< relref "skills" >}}) applies to every source the skill reads.
These are left out first, with no form, and the result names the document or skill each came from.
To leave out a whole type of event, give it the `ignore` role in an `## Event types` section instead.


### Long Periods

A timeline reads at most `stroom.ai.workspace.timelineMaxEvents` (200,000 by default) events.
Each source's events in the period are counted first, and where they are more than that, the agent gives you a day-by-day overview instead: each day's events by source and type, and the busiest days.
You then pick the days to build the timeline for.


### Gaps in the Data

A timeline is only as good as its sources, so missing or odd events are flagged, with counts and examples, rather than smoothed over:

* Starts with no end, ends with no start, and an idle event with no return to activity (or the reverse)
* A source silent on a host for far longer than it usually is (judged by that source's own gaps between events on the host), while other sources show the user active there
* Sessions ended by the idle cap
* Events out of order, or dated in the future
* Two sources' clocks disagreeing about the same thing
* Two windows in focus on a host at once

The spans are still made, and the agent says which ones are uncertain.

Each silence is checked against the same source's events on other hosts over that time:

* A source still reporting from other hosts while silent on the user's is a finding, written to `timeline-findings.csv`, as it may have been stopped on that host.
* A source silent everywhere is noted as an outage of the source.
* A silence that can't be checked (e.g. a source with no host field) is said to be unchecked.

Where a quarter or more of the events couldn't be classified, a source's user field was guessed, or reading stopped early (at the events cap or the time limit), the result starts with _Incomplete:_, saying what is missing and how to complete it.
The charts' titles then end _(incomplete)_, and the timeline's dashboard says so too.


## What was Done to Them

Ask for what was done to the person as well, e.g. _"Include anything done to their account"_, and the agent also reads each source for events whose target is the person: a group or access granted, a password reset, MFA changed, or a failed logon against their account.
The person's own acts on themselves are left out.

Each is labelled by its type and by who did it, and drawn in a lane of its own for each source (_done to them: Directory Events_).
They are never part of the person's own activity: their sessions, spans and themes are the same with or without them.

A source's target field is found as its other fields are, from the `## Fields` lines `target person:`, `target person id:` or `target user:`, else the convention (`user.target.id` or `user.target.name` in Elastic Common Schema).
A source with no target field is listed as left out.


## Themes, Tasks and Activities

The agent finds the themes and tasks unless you ask only for the spans (e.g. _"Show alex.chen's spans by host yesterday"_).
You can also ask for them in words, e.g. _"Characterise alex.chen's activity yesterday"_.
It rolls the activities up into themes in two passes:

1. **In code**, it links activities that share an artifact (a document's title, a file name, a web site and its first path), share uncommon terms, or follow one another closely, and finds the groups among them.
   Each group is a theme, with a profile of its main artifacts, terms and applications.
   Shared terms link only activities within 7 days of each other, and each activity keeps only its strongest links (`stroom.ai.workspace.characteriseTopLinks`, 20 by default), so long timelines stay quick to build.
1. **With the model**, it places the items the first pass couldn't, such as the text of messages and prompts, and the activities it left out.
   Texts that differ only in their numbers, ids, addresses, dates or a path's generated folders share a signature, and are asked about once for all of them.
   Each item is offered only the themes active within 7 days of it, and the model's answers are checked in code.

A theme is named for where its time went.
Artifacts that took less than 5% of a theme's active time are its minor parts: they don't shape its name, are listed apart, and are marked on the chart where they happened (e.g. _"reports.zip, in Monitoring builds"_).
A theme's activities close in time, across sources and hosts, are merged into one bar, cut where the chart's lanes are: at midnight in your time zone in lanes by day, at the start of Monday in lanes by week, and nowhere in one continuous lane.
A theme made only of loose items (e.g. messages or commands) has its own row, from its items' times.

Within each theme, the activities are also grouped into tasks, so that visits to three related sites, interleaved, read as one task rather than three runs of bars:

* **In code**, activities on one lane, close in time, are grouped where they share a category (from an index field named for it, e.g. `url.category`), a site's domain, a document, or two or more significant terms of their titles or searches.
* **With the model**, runs of neighbouring activities that code couldn't group are put to the model, which says whether each run is one thing or separate, and why.
  A run is made one only where the model is confident and names its evidence.

A task is cut where its theme is, so that each part lies within its theme's bar.
A timeline in which nothing groups into tasks has two levels only: themes and activities.

Every row at every level has an id and a parent, and `events.csv` gives each event's activity, task, theme and periods, so you can ask which events make up a row (e.g. _"Which events make up the budget task?"_).
The result also lists each theme's own figures (its active time, activities, events, and first and last times), the most active first.

Theme and task names are inferences, and are said to be.
An item the model wasn't sure of is marked unclear, with its reason.


### Names

The model names the themes and tasks from their evidence, as things done, in the imperative, e.g. _"Review Q3 board report"_ or _"Browse real-estate websites"_.
A theme is named for the tasks it holds.
For each named theme and task, the model also picks what was done (e.g. _Edit_ rather than the _View_ its events most often were), which the chart can colour by.

Where the model names none (with _Quick_ effort, once the budget is spent, or where its answer can't be read), a task is labelled by its events' commonest actions and what they share, e.g. _"View/Edit ledger redesign (50 events)"_, and a theme by its main tasks, e.g. _"Build agent, Run tests +2"_.


### Choosing the Model Effort

Before the model is called, the agent asks you once, in a _Model effort_ form, how much of the work to give the model, with each choice's model calls and rough time:

Effort | What it does
-- | --
Quick (code only) | Calls no model: the themes and tasks found in code are given, labelled in code, and the other items are left unclear.
Standard (recommended) | At most `stroom.ai.workspace.characteriseMaxCalls` (100 by default) model calls, for the themes and tasks together: the days with findings first (e.g. a targeted silence), then the most recent. The rest are left to code, and the result says how much.
Thorough (everything) | Asks the model about every item.

Where no form can be shown (e.g. from an MCP client), the effort can be given in the request, and is otherwise _Quick_, so the model isn't used unasked.

The items are sent to the model outside the conversation, as you, and their tokens count towards the chat's usage.
Where an administrator has set a model for the tools' side calls, they go to that model, else to the chat's own model.
Answers and names are kept in the chat's workspace, so a second run asks only about new items.

A skill's or `AGENTS` document's `## Characterise` section can shape what the model is given: the fields it uses or ignores, and how a field's text is changed first (e.g. cut, masked or lower-cased).
A change to a field's text applies to the events' and spans' labels too.
See [Characterise]({{< relref "skills#characterise" >}}) for the section's lines, and [Standing instructions]({{< relref "../pipeline-admin/configuration#standing-instructions-agents-documents" >}}) for `AGENTS` documents.

Where a source has no field that names what was acted on, or a window title, and none is found in its events' XML, the result says it has nothing to group into tasks or themes, and names up to three likely fields.


### Correcting the Themes

You can correct the themes in words, e.g. _"Move s14 into the budget theme"_, _"Merge the two budget themes"_ or _"Rename the third theme to Review the incident"_.
Corrections are kept with the chat, so a timeline built again keeps them.


## Drawing the Timeline in the Chat

The timeline comes in two views:

* **Themes and tasks** (the default): One chart of the themes, which opens out to their tasks and activities, in a lane per day (or per week, or as you chose).
* **Spans**: Every activity, in a lane per host (or as you chose).

Ask for the spans, or both, e.g. _"Show me the spans by host as well"_.
Choosing lanes only the spans chart has (e.g. by account, a pair or another field) draws the spans without your asking.
The agent draws a view in the chat itself, as a chart in its answer.
Where you haven't said whether you want the timeline in the chat or on a dashboard, it asks.
A timeline is the only chart drawn in the chat: any other kind is made on a dashboard (see [Creating charts]({{< relref "charts" >}})).

Every time the chart shows is in your Stroom time zone preference.
The chart's title says what its lanes are, and the line under it the range of time it covers and the time zone's offset, e.g. _"(2026-10-20 00:00 – 2026-10-27 00:00 (GMT +01:00))"_.
A chart of an incomplete timeline says _(incomplete)_ under its title.

* **Bars**: A bar from each span's start to its end, with its name in it where it fits.
  A span with no end, or that ends as it starts, is a diamond, and one still open at the end of the data is drawn faded to the end of the data.
  Point at a bar for its tooltip (see [A Bar's Tooltip](#a-bars-tooltip)).
* **Start and end events**: A small diamond at each end of a bar gives the event that started or ended it.
  Click it to open that event in Stroom.
* **Detail**: The _Detail_ drop-down draws the chart at another level: _Themes_, _Tasks_ or _Activities_ (or _Themes_ and _Activities_ where there are no tasks).
  It starts at the themes.
  At the activities, each marker is one event in Stroom.
* **Colours**: The _Colours_ drop-down colours each bar _By relation_ (as the theme it is part of, the default), _By kind_ (a focus session, a pair, a task and so on), or _By action_ (by what was done in it).
  A row's children are shaded in its colour.
  The eight names with the most time have their own colours, and the rest are grey, under _Other_.
* **The hierarchy**: Point at a bar to outline its parent and children and fade the rest.
  Click it to keep that, with its tooltip open, until you click it again or press Escape.
  _Show links_ joins each bar to the one it is part of.
* **Picking out a name**: Click a name in the legend to highlight every bar of that name and dim the rest.
  Click it again, or the chart's background, to clear it.
* **Lanes**: Click a lane's name to show only that lane, and click it again to show them all.
* **Zooming**: Drag across the chart to zoom into that part of the period, and again to zoom further.
  _Reset zoom_, or a double-click, shows the whole period and every lane again.
* **Maximise**: Opens the chart larger, in a dialog you can resize, at the same zoom.
* **Help**: The _?_ button says how to use the chart.

The chart is redrawn to fit the chat as you resize it.
Copying the answer as Markdown copies each chart at the level it is drawn at.

A chart is kept readable: at most 200 bars and 20 lanes, bars of the same name close together merged, and very short bars left out, each said under it.
Bars shown as _Other_ are never merged, so each keeps its own time.
A chart with levels that has too many bars leaves out its deepest level first, saying which level it left out and how many bars and markers that was.
For a busy week, the agent offers one day at a time, or only some themes.


### A Bar's Tooltip

Pointing at a bar shows its name, coloured as the bar is, and:

* **From**, **To** and **Duration**, with its active time for a theme or task, e.g. _"7 h 9 min (active 42 min)"_.
* **About**: What it is, e.g. the model's reason for a theme, or how code grouped it.
* **Made of**: Its count of events.
* **Contains**: The first few of its children, for a theme or task.
* **Starts at** and **Ends at**: The events it starts and ends at, for an activity.

Click the bar to keep its tooltip open.
A kept tooltip shows the bar's whole name, with a button to copy it, and its events as links.


### A Bar's Events

In a kept tooltip, click the count of events to list the bar's events in a dialog, _Events of …_, a page of 100 at a time:

* Each event's time, label, type, host, account and object, and a link that opens the event in Stroom, in a dialog over the chat.
* Sort by a column from its heading's menu.
* Filter a column by text, or by its values (with their counts), from the filter row, which the toolbar's filter button shows.

The events are paged, sorted and filtered by Stroom, so a bar of many thousands of events opens as quickly as one of a few.
Only the chat's owner can list them.


### Showing Only Some Themes

Ask to see only some of the themes or tasks, e.g. _"Show only the software development theme"_, and the agent redraws the last timeline's chart for those from its saved tables, with no new search or model calls.
The redrawn chart keeps the parents of every row it shows.


## Putting a Timeline on a Dashboard

A dashboard can't read the chat's workspace, so to see a timeline on a dashboard, ask for it there, e.g. _"Put this timeline on a dashboard"_.
For the themes and tasks, the agent asks you how much detail the dashboard should show: the themes only, the themes and their tasks (recommended, and the default where it can't ask), or every level down to the activities.
The detail is fixed once the dashboard is built: ask again for another.
It then offers a _Create Data Connection and dashboard…_ button (e.g. _Create Data Connection and dashboard (Tasks)…_), for the spans or the themes and tasks, in a folder you choose (the attached dashboard's, if there is one, is suggested).

When you click it, Stroom, as you:

1. Writes the table, down to the detail chosen, as a CSV Data Connection in the folder, e.g. `Timeline sam.patel 2026-10-20 to 2026-10-26 (tasks)`.
   Its description says it is a dated snapshot (whose, the period, when it was built and from which sources) that isn't updated.
1. Writes a timeline chart of it beside it, as a {{< glossary "Visualisation" >}}.
1. Writes the timeline's events as a second Data Connection, e.g. `Timeline sam.patel 2026-10-20 to 2026-10-26 (tasks, events)`, each event with the bars it is part of.
1. Opens Stroom's New Dashboard dialog in the folder, for a dashboard of the chart and a table of the events.

The chart draws each bar with its name in it, each bar above its children, coloured by theme (or by kind or action, through its _Colour_ field).
Its lanes are those of the chat's chart: a day each up to 7 days, a week each past that, a theme or a host each, or one lane where the lanes were combined.
Hovering over a bar shows its whole name, from, to, duration and active time, its events and its kind.
Clicking a bar lists its events in the table beside it, each of which opens in Stroom; clicking it again, or the chart's background, lists them all.
Where the events can't be written (e.g. too many for a Data Connection), the table holds the timeline's rows instead, and a click narrows it to the rows starting within that bar's time.

Each build of a timeline gets its own Data Connection and Visualisation, so the dashboards built on an earlier one are left as they are.
A name an earlier build holds is numbered for the new one, e.g. `… (tasks 2)`.
Clicking the same build's button again rewrites its own documents.

{{< warning >}}
The Data Connection holds the user's activity, with the folder's permissions: anyone who can view the folder can read it.
The button's warning says so before you click.
{{< /warning >}}

You need permission to create documents in the folder, the ECharts charting library installed (see [Creating charts]({{< relref "charts#before-you-start" >}})), and a table of at most 100,000 rows.
The themes and tasks exist only once the timeline has been characterised.


## Remembering What was Learned

Where you are running a [skill]({{< relref "skills" >}}), the pairs and roles the agent found in the user's events, and any you gave it, can be added to the skill's `## Event chains` section, so the next timeline uses them from the start.
The agent offers the change for you to review, if you can edit the skill's document.
Without one, it can offer a new skill, or keeps them for the chat.
See [Event Chains]({{< relref "skills#event-chains" >}}) for how they are written.


## The Timeline's Files

Each timeline's tables are written to the chat's workspace, under `/outputs/timelines/<user>/`, for the agent to query further, or for you to download (see [Workspace files]({{< relref "using-the-chat#workspace-files" >}})):

File | Holds
-- | --
`spans.csv` | Every activity, with its start, end, label, what happened, lane, kind and theme, and the events it starts and ends at.
`themes.csv` | The themes, with their days, active minutes, activities and evidence, and a band for each period.
`levels.csv` | Every level of the themes chart: the themes and periods, the tasks, and the activities and events, each with its id, level, parent, what was done in it, and how its members were chosen.
`periods.csv` | The periods, with their kind, key, start and end, how each end was seen, and their evidence.
`sessions.csv` | The focus sessions.
`actions.csv` | The user's actions, each with its label and where it was attached.
`events.csv` | Every event read, with its label, type, account, how it was classified, the activity, task, theme and periods it is part of, and the fields kept.
`events.jsonl` | Where whole objects are kept, a line for each event holding them.
`daily-activity.csv` | The active time each day.
`focus-windows.csv` | How long each window was open.
`data-quality.csv` | The data-quality flags.
`timeline-findings.csv` | The findings, such as a source silenced on the user's host.

To have more of each event's fields in `events.csv`, e.g. the bytes sent, ask for them (_"Keep the bytes sent field"_), or name them for every timeline in a `## Fields to keep` section of a skill or `AGENTS` document, at most 10 for each source:

```markdown
## Fields to keep
- Proxy Events: bytes.sent, url.domain
- *: file.name
```

A measure for each activity or theme is then a question about the table, e.g. _"Total the bytes sent in each task"_.
Where an event holds several values of a field, they are written in one cell, in the order the index holds them, separated by `, `, with a count of them in a column of its own.
A field that holds an object, or a list of objects, is written whole to `events.jsonl` instead, keyed by each event's stream and event id.

Times in the tables are in UTC; the results and the chart show them in your Stroom time zone preference.

The timeline is built by the `activity_timeline` tool, which MCP clients can call too; the chart in the chat (`gantt_chart`) and the dashboard button (`propose_timeline_dashboard`) are in the chat only (see [Tool reference]({{< relref "../agent-tools/tool-reference" >}})).
