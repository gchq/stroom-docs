---
title: "Aggregated feeds"
linkTitle: "Aggregated feeds"
weight: 12
date: 2026-11-16
tags:
  - ai
  - feed
  - pipeline
description: >
  Onboarding a feed that carries several sources at once, one group of its source types at a time, each with a pipeline and index of its own.
---

Some feeds carry several sources at once.
A collector may wrap every source's message in the same fixed fields (host, time, source), with the message's format depending on the source.
Or a field of the record itself may say which source it came from, and so which fields it has, as Azure's unified audit log does with `Workload` (`ExchangeOnline`, `SharePoint`, `AzureActiveDirectory`, and so on).

The agent onboards such a feed in parts: each build translates one _source type group_, made of the sources you pick for it, and the rest are left for later builds.
This is a kind of [onboarding]({{< relref "onboarding" >}}), so everything on that page applies to each build as well.


## Terms

Term | Meaning
-- | --
Source type field | What tells the sources apart: a field at any depth (e.g. `event.Workload`), a value inside the structured data a string field holds (e.g. `event>logger_name`), a stream meta attribute that you name, or a combination of these where only two together tell the sources apart (see [Reading the Source Type](#reading-the-source-type)). A field that tells kinds of event apart within a source is a kind field, as usual, and never part of the source type field.
Source type | The records one row of the registry matches: a value of the source type field, an anchored pattern on it (e.g. every log file under `/var/log/mail/`), or an item of a value that is a list; for a combination, a match on each part. The `(no value)` source type holds the records in which the field has no value.
Source type group | The source types one translation handles, e.g. a _Messaging_ group of `ExchangeOnline` and `MicrosoftTeams`. A group has one field mapping, one XSLT and one pipeline, and a build makes at most one group.
Scope | The source types a build covers, which are its group's. The survey, samples, classification, draft and checks read only the scope's records; the others are counted by source type and nothing more.
Registry | A {{< stroom-doc "Documentation" >}} document named `<feed> source types`, which lists the feed's source types and what became of each. It is made in the build and promoted beside the feed, where later builds find it.


## How it Starts

The agent works out that a feed is aggregated in one of these ways:

* **From the survey**: When [surveying the feed]({{< relref "onboarding#surveying-an-existing-feed" >}}) finds a field whose values mark records that differ in their fields or message formats, it asks you in a form which field says which source a record came from, or whether the feed is one source.
  A feed of one source never sees this question.
  The candidates are read from the first records of five streams spread over the feed's life, 4,000 records between them by default, and the form says what was read.
  Each candidate's values are then counted further into each stream too, past its first records, so the form gives each field with how many values it has in how many records of how many streams, and the shares of its commonest values (e.g. _6 values in 1,850 records of 5 streams: a 41%, b 22%, …_); where the time ran out first, it says how many of the streams were read.
  The form is asked once: reading more values doesn't ask it again, and your answer is kept in the build as soon as you give it.
  If you know the feed is aggregated, say so; the agent then looks harder for the field.
  Ask it to read more streams, or more records of each, and the form is shown again over the wider reading.
* **From a meta attribute you name**: For a feed whose source is given by a header of each stream part rather than a field (e.g. a proxy's aggregate of many hosts' parts), tell the agent which attribute it is.
  The agent never looks for one itself.
  Every record of a part has the part's value, so a group skips a whole part that isn't its own at once.
* **As an assessment**: Ask to assess a feed (_"What sources does the AZURE-AUDIT feed hold?"_) and the agent starts an _assessment_ build, which only surveys the feed, writes its registry with every source type parked, and promotes the registry beside the feed.
  Nothing is onboarded, and you can then onboard its source types a group at a time.
  A survey outside a build keeps nothing, so the agent offers an assessment when you ask only to survey a feed.
* **From the registry**: A later build on a feed that has a registry surveys the feed afresh, carries on from the registry, and offers you the parked and new source types.


### Reading the Source Type

The source type isn't always a field of the record itself.
A collector may hold each source's own message as text in a string field, e.g. escaped JSON in `event` whose `logger_name` says the source, with the message's format varying from record to record.

* **A value held in a string field**: The agent reads into a string field holding JSON (even JSON encoded twice), XML, key=value pairs or a syslog header, up to three levels deep.
  `>` steps into a held value and `.` into an object or element, e.g. `event>payload.logger_name`.
  The format is told record by record, and the same name in several formats is one reading.
  Where the formats name it differently, readings are tried in turn, joined by `|` (e.g. `event>logger_name | event>xml:@logger`), and you confirm them as you confirm a field.
* **Plain text is never read** for a source type, as its words would make false source types.
  Records whose field holds plain text, or that lack it, fall to the `(no value)` source type, which you place like any other; it is never taken as a real source.
* **A combination**: Where no single field tells the sources apart, but two together do (e.g. `system` says the product, Teams or Skype for Business, and `event>logger_name` inside it says the log), the agent proposes the pair, joined by `+` (`system + event>logger_name`), with the evidence: within each value of one, the other's values have records of shapes of their own.
  A pair is only proposed where the records' shapes justify it; three or four parts only when you name them.
  The registry's rows then match each part with `=` (exactly), `~` (a pattern), an item of a list, or `*` (any value), e.g. `= Teams + *`.
* **Never a kind**: A field named like a kind of event (an event type, action or operation) is never offered as the source type field, or as part of one.

A record's own field is offered before a held value, unless the held value tells the sources apart clearly better.
The group's XSLT reads the source type exactly as the agent's tools do.

Only one build at a time can be open on an aggregated feed.
Another is refused, naming the open one: promote it, delete its folder to abandon it, or carry on in it.


## Choosing the Source Types

Once the survey is complete, the plan's _source types_ step profiles each source type and shows you a table of them, so you can see which are worth translating:

* **Size**: its records and bytes, with its share of the feed, per day, and how many of the streams read hold it.
* **Shape**: its message formats (with how many failed to parse), its fields with how often each is filled, and how varied its records are.
* **Content**: its commonest kinds of event, its log levels, signs of an audit trail or of operational traffic, and a suggested category (security audit, operational, network or diagnostic noise), with a confidence and what it rests on.

The agent suggests, and you choose:

1. **Patterns**: Where the field's values are many paths or names, the agent proposes anchored patterns instead of a row a value, narrower before wider (`^/var/log/mail/audit/` before `^/var/log/mail/`), and you choose between the patterns and one source type a value.
   Where the values are lists (e.g. `Mail Server, Web Server`), it proposes a row an item instead, the rarest first, because a record whose list holds several items is the first row's.
1. **The group**: A form lists the source types, each with its share and formats, for you to tick those that go in this build's group, and asks for the group's name, filled in with the agent's suggestion.
   The source types you leave out are _parked_, for a later build.

The registry's rows are tried in order and the first match wins, so a row that no record could reach (an earlier row always matching first) is refused.
Each row has a status:

Status | Meaning
-- | --
`translated` | A group's XSLT translates it.
`parked` | Left for a later build, with your reason.
`dropped` | Never to be translated, on your word only.
`new` | Met after the registry was made, e.g. by a coverage review.

Naming an existing group adds the chosen source types to it, and they join its pipeline and output feed when it is built.
Naming an existing group with none chosen has the build change that group alone.
Removing a row that is translated, or changing a translated row's value or pattern, is confirmed in a form; a translated row can't be renamed, so add the new row and remove the old one.

If you name a source type that the survey hasn't met, the agent can find it in a stream you know holds it, or search the streams the survey hasn't read, newest first.
Its records then count in the survey like any other source type's.

The feed's system name and environment are recorded in the registry, and a source type whose system differs can have its own system name.


## Building a Group

The group is built like any events translation, from a field mapping drafted from the scope's records only:

* **A pipeline of its own**: Each group has a pipeline, named `<feed> <group>` by default, whose one XSLT is the group's.
  Every group's pipeline reads every stream of the feed, as a processor filter chooses streams, not records, and passes over the records of other source types, counted and not logged.
  The pipelines are kept apart, each with its own processor filter, priority, reprocessing and errors.
* **Where its Events go**: When a new group is first saved, a form asks whether its Events go into the same feed (the default) or into an output feed of its own, which the agent then makes.
* **Shared modules**: The feed's first group makes two XSLT modules, `<feed> common` (the Event parts every source shares: its time, System, Generator and Device) and `<feed> helpers`.
  Later groups reuse them and keep only what differs, written in the group's own XSLT for that group alone, so a group never changes what the shared modules write for the others.
  A group imports only the common module, which imports the helpers and any of your site's libraries.
  The common module's Generator is the feed's own, naming no one source type: the agent asks you for it once, and keeps it in the registry for later builds.
  These modules are generated, so change them through the agent rather than by hand (see [Shared modules edited by hand](#shared-modules-edited-by-hand)).
  Once promoted, a module is never changed in place: a build that changes one (e.g. adding a shared call, or bringing the helpers up to date) makes a new version of it, `<feed> common V1.1`, imported only by the build's group, while the other groups keep importing the version they import.
  A new version of the helpers brings a new version of the common module that imports it.
  The build's status says when a feed's groups import different versions of a module.
* **Formats**: A group's messages are read in their own format (JSON, XML with its namespaces, syslog, key=value), however few of the feed's records are in it.

Once the source type field is set, kinds of event are told apart within each source type, not across the feed: the survey asks no feed-wide kind field, and a group's kind field can be one inside a held value (e.g. `event.component`).
Times are never offered as kind fields.

A group's Events come only from its own source types.
A constant of the group's (e.g. a Device or System name, or a Generator) that names another of the feed's source types is put to you in a form, to change or to keep.

A group whose pipeline is already promoted is changed by **a new version** of its pipeline, without asking, keeping the current one for history.
The new version's XSLT is named after it.
A new version takes over the group's registry rows, and the current pipeline runs on unchanged until you retire it.

A source type belongs to one group, so one that another group translates is refused.
If you don't want a pipeline per group, ask for the feed to be translated as one source: one mapping covers every source type, and the translation logs, once a stream, any value of the source type field that the survey didn't see (`New source type 'X' in <field>, not seen when this feed was surveyed`), so that you know to survey the feed again.


### Shared Modules Edited by Hand

Before a build writes the feed's common module or helpers, the agent checks whether the module has been edited in Stroom since the agent last saved it.
If it has, nothing is written yet, and a form says who changed it, when, and what changed (e.g. a value of the common module, and what it was), then asks you:

* **Keep the edit (recommended)**: The module keeps your edit, and what the build adds is generated beside it.
  Values you edited in the common module are what later groups are split and documented from.
* **Discard the edit**: The module goes back to the code the agent generates.
* **Stop**: Nothing is changed.

The helpers are asked about first.
An edit that can't be kept (a common module changed in more than its values, or helpers too old for the build's additions to be generated beside them) offers only discard or stop, saying why.
From an MCP client without forms, the agent asks you in the chat.

The build's status warns of a module edited by hand that a group imports, naming what changed, as the group runs it as edited, and promotion reports such modules too.


## Stepping, Processing and Coverage

Records of other source types produce no Event in a group's pipeline, and aren't faults.
Stepping counts them apart, by source type, as _passed over_, and never as records with errors; a step in which every record is passed over checks nothing, so it doesn't pass.
Processing logs nothing of them, so a group's pipeline writes no Error stream for them.

A [coverage review]({{< relref "builds-and-promotion#what-the-checks-cover" >}}) of a group's pipeline judges the kinds of event it missed against the group's own source types:

* A kind of a source type that another group translates is left to that group's pipeline, never reported as missed.
* A kind of any other source type is reported as passed over, with a count of the records passed over in the raw streams processed.
* A value that no row matches is added to the build's registry as `new`, for a later build to offer you.


## Indexes

Each group has an index of its own, even where its Events go into the same feed as another group's.
Its indexing pipeline's processor filter selects only the Events its group's pipeline wrote, and promotion keeps it so.
The agent suggests an index name like the feed's others, with the group in it, and refuses a name that another group's index has.

The first build's indexing backend and field naming are the feed's, kept in the registry: later builds inherit them without asking, and you must confirm in a form to change them.
Ask for one index shared with another group's Events (_"in the same index as the Messaging group"_) and the plan is the union of the two groups' fields; a field already indexed with another type or meaning is put to you, and promotion waits until each clash is settled.
A constant field (one the index plan writes as a fixed value) is told by its value, never its description: the same value is the same field.
A new value is no clash on Lucene, where the documents from then on hold it and those before keep the old, and the result says so.
On Elasticsearch, whose constant fields can't change their value in an index, a new value is a clash: you choose a new index version (recommended), or keeping the index's value.


## Promotion and Later Builds

Promotion lays the feed out [by role, then version]({{< relref "builds-and-promotion#where-documents-go" >}}), in a folder of the source's own where the feed's folder holds other sources' folders.
The registry goes in the feed's folder, the common module and helpers in `Common` and `Helpers` folders of their own, each in a version folder, and a group's documents in a folder named after the group, by role and version.
A group's own output feed goes in the group's folder.
The build's survey document always stays in the build, and its test feed is tidied up.

For example, an Azure audit feed after its _M365 Messaging_ group is promoted:

{{< stroom-tree "Feeds" >}}
  {{< stroom-tree "AZURE-AUDIT-EVENTS" "The source's own folder" >}}
    {{< stroom-tree-doc "Feed" "AZURE-AUDIT-EVENTS" >}}
    {{< stroom-tree-doc "Documentation" "AZURE-AUDIT-EVENTS source types" "The registry" >}}
    {{< stroom-tree "Common" >}}
      {{< stroom-tree "V1.0" >}}
        {{< stroom-tree-doc "XSLT" "AZURE-AUDIT-EVENTS common" >}}
      {{< /stroom-tree >}}
    {{< /stroom-tree >}}
    {{< stroom-tree "Helpers" >}}
      {{< stroom-tree "V1.0" >}}
        {{< stroom-tree-doc "XSLT" "AZURE-AUDIT-EVENTS helpers" >}}
      {{< /stroom-tree >}}
    {{< /stroom-tree >}}
    {{< stroom-tree "M365 Messaging" "The group's documents" >}}
      {{< stroom-tree "Events" >}}
        {{< stroom-tree "V1.0" >}}
          {{< stroom-tree-doc "Pipeline" "AZURE-AUDIT-EVENTS M365 Messaging" >}}
          {{< stroom-tree-doc "XSLT" "M365 Messaging" >}}
        {{< /stroom-tree >}}
      {{< /stroom-tree >}}
      {{< stroom-tree "Indexing" >}}
        {{< stroom-tree "V1.0" >}}
          {{< stroom-tree-doc "ElasticIndex" "azure-audit-m365-messaging" >}}
        {{< /stroom-tree >}}
      {{< /stroom-tree >}}
    {{< /stroom-tree >}}
  {{< /stroom-tree >}}
{{< /stroom-tree >}}

The review lists the changes to production that promotion makes: reference data a group's pipeline lacks for its lookups (only ever added), and fields an index gains (forward only).
Nothing promoted is rewritten: a later build's new version of a group's pipeline or of a shared module is promoted beside the one it follows.

{{< warning >}}
Source types are translated forward only.
A source type moved out of parked is translated from the next processing on, but its history isn't.
To backfill, reprocess the period's raw streams through the group's pipeline, which reruns only that group, or process them through a new version of the group's pipeline, which leaves the old version's Events alone.
Where both versions write to one index, it holds both versions' documents for the period, and a group's indexing filter names the pipeline whose Events it reads, so a new version's Events are indexed only by a filter naming it.
Reprocessing is yours to start; the agent doesn't.
{{< /warning >}}
