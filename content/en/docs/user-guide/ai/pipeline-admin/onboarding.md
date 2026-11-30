---
title: "Onboarding a data source"
linkTitle: "Onboarding a data source"
weight: 10
date: 2026-10-22
tags:
  - ai
  - feed
  - pipeline
description: >
  Building a new source's feed, translation, pipelines and index with the agent, or a discovery index of raw data, or reference data.
---

The agent can onboard a new source of data with you: from samples of the data to a feed, a translation into Stroom's event-logging XML, the pipelines that process it, and an index of the events.
It can also index raw data as it is, to explore it, or load a table of reference data.
Its tools follow a plan, and every result says what the next step is, so the work keeps moving until it is done.

The same tools are available to MCP clients outside Stroom (see [Agent Tools]({{< relref "../agent-tools" >}})).


## What Kind of Work

Say what you have and what you want, and the agent picks the kind of work that fits, asking you when more than one would:

You have | You want | The work
-- | -- | --
Samples of a new source | Its events translated and indexed | Onboarding a source (below)
A feed already holding data | A translation for it | Onboarding, starting from the feed's streams, which the agent surveys for the kinds of event in them
A feed whose data a pipeline already translates (the agent's, written by hand, or a content pack's) | To change the translation, or to index or forward its Events | Onboarding [from the existing translation]({{< relref "existing-translations" >}}), copied as a new version or described in place
A feed carrying several sources at once | Some or all of its sources translated, or to know what it holds | An [aggregated feed]({{< relref "aggregated-feeds" >}}), onboarded a group of sources at a time, or first assessed
Several feeds of the same source | One translation for them all | A [build of several feeds]({{< relref "several-feeds" >}})
Events already in Stroom | An index of them | Only the indexing stage
Raw data (JSON, delimited text or XML) | To see what it holds, before or instead of writing a translation | A [discovery index](#discovery-indexes)
A table to look values up in (users, assets, codes) | Reference data, on its own or for a translation's lookups | A [reference data build](#reference-data)
Events in Stroom | Sent on to ArcSight | CEF output
A pipeline in production | To fix or change it | A new version (see [Editing pipelines]({{< relref "editing-pipelines#changing-production-pipelines" >}}))

Each build is started as one kind (events, discovery, reference, or an assessment of an aggregated feed), and its plan then follows that kind of work from the start.


## How a Build Works

The work is done in a _build_: a folder of its own, under the build workspace folder (`System/MCP Workspace` by default), holding the documents the tools make for the source.
The tools change only the documents they made in a build, and refuse to write anywhere else.
When the build is finished and checked, _promotion_ moves its documents to their final folders.

{{< stroom-tree "System" >}}
  {{< stroom-tree "MCP Workspace" "The build workspace folder" >}}
    {{< stroom-tree "acme" "The build for the ACME firewall logs" />}}
  {{< /stroom-tree >}}
{{< /stroom-tree >}}

Ask for it in plain words, e.g. _"Onboard the ACME firewall logs, samples are in stream 123"_, or attach a feed or folder and choose the onboarding question the chat offers.
The agent then works through the plan with you, which you can follow in its task list:

1. **Start**: The build is made, and the samples are profiled to tell their format and fields.
   Samples can be text you give, streams already in Stroom, or files you upload; files are profiled once the feed is made and they have been uploaded to it.
   If you name a build that already has steps done, in a chat not yet working on it, the agent asks whether to carry on from it or start afresh.
   Starting afresh deletes nothing: you choose a new build name, or delete the build's folder yourself.
1. **The events pipeline**: A feed, the samples uploaded to it, a pipeline from one of your pipeline templates, and a translation XSLT generated from a field mapping the agent drafts and you agree.
   Before the mapping is drafted, you and the agent [classify the kinds of event](#classifying-the-kinds-of-event) your documentation doesn't cover.
   Every record of the samples is stepped through it, processing is started, the Events it writes are checked against the event-logging schema, and the source's notes and documentation are written, with its field mappings.
   Any field that processing reports as [read by no rule](#fields-no-rule-reads) is then put to you.
   The agent can't start indexing or promote the build until the pipeline's documentation is written, and the build's status shows the documentation as pending until then.
   The agent asks about indexing (the backend, cluster, index template and field naming) only once the build has Events, and indexing isn't verified, nor a dashboard proposed, until the index holds the build's current Events.
   If you say to leave indexing (or another stage) for later, the agent records it and doesn't press on with that stage.
1. **Indexing**: An index plan drafted from the Events (following a field convention such as ECS where you want one), the index document, and an indexing pipeline, verified with test searches, and documented.
1. **CEF output** (if you want it): A CEF mapping of the Events, a pipeline for it, stepped and documented (see [CEF Output](#cef-output)).
1. **Promotion**: The build's layout is shown as a tree for you to confirm, then its new documents are moved into place, by role and version, any working copies of production documentation are written back over them (after a backup), the build's processor filters are handed over disabled, for you to enable, and its test data is tidied up (see [Builds and promotion]({{< relref "builds-and-promotion#what-promotion-does" >}})).


### Pipeline Templates

The events pipeline inherits from one of your translation pipeline templates, never a copy of one.
If no template has the parser the samples need, the agent offers a template with its parser replaced by the right one (e.g. an XML fragment parser for XML fragments).
Only when Stroom has no translation template at all does the agent build an events pipeline of its own, made as Stroom's standard Event Data templates are, as a last resort.


### CEF Output

A CEF forwarder sends the Events on to ArcSight, written as CEF lines.
Its shape comes from the forwarding template or earlier forwarder you name, the template your standing instructions give, or the forwarder the build copied.
With none of these, the agent asks you which shape you want, but only where one of your forwarding templates has two stages.

* **One stage**: The forwarder's own XSLT writes the CEF lines, and the pipeline sends them on.
* **Two stages**: The template leaves an XSLT for the forwarder to supply (a _flattener_), then runs one or more shared XSLTs of its own, the last of them writing what is sent (e.g. Kafka records).
  The agent drafts only the flattener, handing each CEF line on in the form the first shared XSLT reads, and in the namespace it reads it in (often the event-logging namespace).
  Topics and Kafka settings are the shared XSLTs' to set, so the flattener has none, and the shared XSLTs are never changed.

For two stages, the hand-off is checked before the flattener is saved: the draft is run through each shared XSLT the template runs, in turn, to the last one's output.
A shared XSLT that can't be run on its own is left to stepping.
The review then reads the CEF lines at the shared stage, and the Events at the flattener's input.
What the flattener writes isn't Events, though it may be in the event-logging namespace, so it isn't checked against the event-logging schema.

CEF sends times as milliseconds since 1970.
An Events time with no offset is read as UTC, the same on every Stroom node, whatever the node's own time zone.


### Text Formats

For text that isn't XML or JSON, the agent writes a {{< glossary "Data Splitter" >}} from a description of the format (delimited, regular expression, key=value, or syslog), never by hand first.
It is run on the samples, and through Stroom's own Data Splitter parser, which must read the samples as the agent expects before the Data Splitter is saved.
Its read buffer is sized for the longest record in the whole of the sample streams, not just the part the agent profiles, as a record longer than half the buffer is lost.
For delimited text, the Data Splitter isn't saved while any record has more cells than the header (usually a value holding the delimiter, which needs a quote), or while a quoted value spans lines that the Data Splitter would split into separate records.

The agent tells these formats apart: RFC 3164 and RFC 5424 syslog, CEF (with or without a syslog header), LEEF, key=value lines, and timestamped text in several time layouts (ISO 8601 with a space or `T`, bracketed, Apache and US).
Beyond the shapes it detects, the agent writes the Data Splitter itself, and it is checked against the samples and Stroom's parser in the same way before it is saved.

A pipeline has one parser, which reads the raw stream.
XML or JSON held inside a line (e.g. a syslog message holding an `<Event>`) stays one field in the Data Splitter, and is read in the translation.

For JSON, the agent names any string value over 10,000 characters, which Stroom's JSON parser cuts short with a warning, and asks you whether the field must be kept whole.
If it must, the parser's `stringTruncateLength` is raised past the longest value; if not, the mapping keeps only the start of it.
A value holding a NUL character (`\u0000`) needs nothing done: Stroom's XML writer removes it.

Stroom writes Events holding other control characters (e.g. a form feed in a chat message) as XML 1.1, and the agent's checks read them as XML 1.1 too.
Where XML isn't well-formed, the check says the line and column, the event and stream it is in, and shows an excerpt with its control characters visible.
Quoted key=value values with backslash-escaped quotes, and CSV values with doubled quotes, are unescaped wherever the Data Splitter reads them, e.g. in a syslog message's body.
Text inside a quoted value (e.g. `subject="ref=123 status=paid"`) is that value, not pairs of its own.


#### Several Formats in One Feed

A feed whose lines come in two or more formats, each at least a tenth of its records, is profiled as _mixed lines_, with each format's share of the records and an example of each.
A feed mostly of one format is treated as that format.

The Data Splitter then has one part per format, tried in order, and the first part that fits a record reads it.
Every format present gets a part, even one under a tenth of the records, and timestamped text gets a part for each shape of its time.
Each record carries the name of its format in a `variant` field, and the field mapping is drafted for each format separately, so each has its own time field and time format.
A record that no part can read is kept whole as `unparsed`, rather than lost.


#### Stack Traces

Lines that continue an entry are grouped with it before formats are judged, so a stack trace doesn't hide a feed's format.
These include indented lines, Java frames (`at ...`), `Caused by:`, `Suppressed:` and `... 12 more` lines, exception lines (e.g. `java.lang.IllegalStateException: ...`) and Python tracebacks.

An entry and its trace are one record, with the trace kept whole in a `continuation` field.
The exception the trace starts with and its message become the fields `exception` and `exception_message`, not a kind of event.
The agent asks you how much of each trace the Events keep: all of it (the default), its first 20 lines, or only the exception line.


#### Key=Value Variations and LEEF

Key=value logs vary a lot between products, and the agent reads these common variations:

* **Text around the pairs** (e.g. iptables' `IPTABLES-DROP: IN=eth0 … DF PROTO=TCP SYN`, or OpenLDAP's `conn=1 op=0 BIND dn=…`): each run of words that isn't a pair is kept as a `words` field.
  When every record starts with the same few words, such as a time and a host, they become fields of their own.
* **Pairs separated by `, ` or `; `** (e.g. Cisco ISE, Postfix and sudo): the agent detects the delimiter.
  Values run to the next delimiter, keys can hold spaces (`Device IP Address=`), and a trailing delimiter is allowed.
* **`key:"value"` pairs** (e.g. Check Point's Log Exporter, `action:"Accept"; ifdir:"inbound"`), including in a syslog record's structured data.
* **LEEF 1.0 and 2.0** (IBM QRadar), alone or after a syslog header: the header's fields, then the attributes, split by the delimiter the header declares (LEEF 2.0) or by a tab (LEEF 1.0).
* **Syslog messages** that are key=value in some records and plain text in others: each record's form is recorded in a `message_format` field.
* **`Key value` parts separated by ` - `** (e.g. `User alice - Group(s) "Staff - North"`), where dashed keys outnumber `Key: value` keys: a quoted value is read to its closing quote, so a dash inside it is kept.

Quoting is read correctly or kept, not lost: escaped quotes inside quoted values (`msg="said \"hi\""`), quoted values holding `=` or `|`, Windows paths, single quotes, and CEF's escaped `\=` and `\|`.
A key=value line with an unclosed quote is kept whole as `unparsed`.

If a message field has the same name as a syslog header field (e.g. Palo Alto's `app` and the syslog `app`), Stroom keeps both, and the field mapping reads the message's value by its position (`data[@name='app'][2]`).


#### Syslog Inside a Wrapper

Syslog is often relayed or wrapped before Stroom receives it.
The agent recognises these cases by their format alone (RFC 3164 and RFC 5424), whatever the product:

* **Syslog within syslog**: A relay's header is read under `relay_` names (e.g. `relay_time` and `relay_host`) and the source's header keeps the plain names, so the event's time and host are the source's.
  The relay's time is the last one considered for the event.
* **Relayed and direct lines in one stream**: The relay header is optional in a single regular expression, so a kind of event is one rule however its line came.
  There are two parts only when the relayed sources use another header format.
* **A collector's words before each syslog line**: The words are read first, then the syslog line after them.
* **A syslog line in a JSON field**, or what follows the host in an RFC 5424 header: The field mapping extracts the header's parts from the field, and reads any pairs in its structured data and message.
* **JSON encoded twice**, in a field or a whole line: The string of JSON is parsed again.
* **CEF after rsyslog's RFC 3339 header**: The header's time, host and tag are fields of their own.

RFC 5424 structured data is read element by element, so a `]` that is escaped or quoted in a value doesn't end it.
Only one level of relay is detected, and a collector's words aren't detected in a feed of mixed lines.


#### Events over Several Lines

Some sources write one event over several lines that share a key.
In Linux auditd, for example, each line is `type=X msg=audit(1791709234.390:4506): ...`, and the lines sharing an `audit(...)` value are one event.
The agent finds the field that ties consecutive lines together and the field that names each line, and suggests a key only when the lines of one event are of different kinds, so that lines written in the same second aren't taken for one event.

Consecutive lines sharing the key become one record, with each line's fields nested under its name (e.g. `SYSCALL/exe`).
The time comes from an epoch in the key where there is one, otherwise from a line's own time field, and the kind of event comes from the first line's name.
This works for any key=value lines tied by a field, such as auditd's raw output, auditd forwarded by `audispd` (with its `node=` host kept), `ausearch` output (its `----` and `time->` separator lines are passed over) and an application's transaction log.

Some sources put the key only on marker lines between sections.
ModSecurity's serial audit log, for example, writes each transaction as sections marked `--5f005215-A--`, `--5f005215-B--` … `--5f005215-Z--`.
The agent recognises any markers of that shape, where one token holds over a run of markers (the key) and another changes (the section's name).
Each transaction becomes one record, with each section kept whole under its marker's name (e.g. `B/text`), and `Key: value` lines inside a section are read as fields.

Lines tied by a key held in plain text (e.g. a PostgreSQL session id, or a request id in brackets) aren't detected, as picking the right token from free text would be guesswork.
The agent asks you which value ties an event's lines together, and uses that as the key.

{{< warning >}}
Lines of different events that interleave aren't put back together: the agent warns you, and each such event is read as several records.
`ausearch -i` (interpreted) output isn't key=value, so give the agent raw output instead.
{{< /warning >}}

Stroom's parser removes characters that XML doesn't allow before reading the text.
The agent names any it finds, and where they separate fields (e.g. `\x1d` in auditd's ENRICHED format), advises a {{< pipe-elm "FindReplaceFilter" >}} before the parser to turn them into spaces.


### Timestamps

Every Event gets a valid `TimeCreated`.

Where a record holds several times, the draft chooses the event's time by what each field's name says.
It prefers a field named as the event's time, then one that may be (e.g. `created_at`, `start`, `end` or `date`), then one whose name says nothing.
A time that belongs to something else (e.g. `expires`, `valid_*`, `last*` or `*modified*`) is never chosen, and is kept as `Data`.
The record's own time comes before its container's (e.g. a syslog header's), and the container's is used for any record that lacks its own.
Where two times are equally likely, the agent must choose between them before the translation can be built, and the draft's notes list every timestamp field.

Numbers are read as epoch times, from seconds to nanoseconds, where they fall between 1990 and 2100.
A value before September 2001 is read as a time only in a field named as one, as is a Windows FILETIME.
Time formats are checked as {{< xslt-func-link "format-date" >}} reads them, including optional sections (`[.SSSSSS]`), alternatives (`[A][B]`) and quoted literals.
Time fields that only repeat the event's time in every record are listed as ignored, so they aren't reported as [read by no rule](#fields-no-rule-reads).

Where the source doesn't give a full time, you decide where the rest comes from:

Case | What the agent does
-- | --
No time at all | Asks whether to use the time Stroom received the stream (`ReceivedTime`) or created it (`CreatedTime`), both approximations, or to leave it to you. The processing time is never used.
Only a time, with the date in a header line (e.g. `Log opened 2026-10-11`, then `22:14:03 ...`) | The Data Splitter reads the header as a record of its own and carries its date onto each line after it, as `header_date`. The header writes no Event, and a later header (e.g. `Day changed to ...`) replaces the date.
Only a time, with no header | Asks whether the date comes from when Stroom received or created the stream, or from a date in the file name (`RemoteFile`) where the sample has one.
Times that pass midnight in a log of times only | Adds a day when a time goes back past the one before it.
Some values don't match the time format | Names the other time layouts, with an example of each, before saving, so that each layout is read.
A record whose time won't parse | Only if you agree, writes the received time for that record and logs a warning naming it.

A time with no zone or offset is never assumed to be UTC, so the agent asks which time zone the source writes in.
You can choose UTC, a zone the records themselves name, or an offset guessed from how far the sample's latest time is from when Stroom received it, or name another zone.
Until a zone is set, the build warns that Stroom would read those times as UTC.
Times that carry their own zone or offset, and epoch times, need no answer.

Where the records give their zone themselves, in a field or a stream meta attribute, you can choose to have each time read in its own record's zone, with a default zone you choose for records that give none.
Stroom reads IANA zone names (e.g. `Australia/Sydney`), `UTC` and offsets such as `+10:00` or `UTC+10`.
Offsets whose meaning is plain but that Stroom can't read (e.g. `+5:30` or `+10.5`) are rewritten so that it can.
Abbreviations such as `AEST` are mapped to a zone only as you say, as some (e.g. `IST` and `CST`) stand for more than one zone.
Before saving, the agent checks the sample's zones as Stroom will read them, and names any that Stroom couldn't read, as Stroom would otherwise read those times as UTC, with only a warning in its logs.

{{< note >}}
When stepping, a line just after midnight in a log of times only shows the day before, though processing gives the right day.
This is because stepping keeps {{< xslt-func-link "put" >}} and {{< xslt-func-link "get" >}} to one record.
A date from a header line is carried by the Data Splitter, so it is the same in both.
{{< /note >}}

The agent doesn't use {{< xslt-func-link "format-date" >}} to complete a time without a date.
It fills a missing date from the stream's create time, and for a time later than that, goes back a whole month rather than a day, which suits syslog's missing year but not a log of times only.


### Surveying an Existing Feed

A build working from a feed that already holds data surveys its streams, spread over the feed's lifetime, and groups their records into kinds of event.
Every part of a stream the agent reads whole (up to 20 parts) is read, each to its own budget of records, as a source can write different data to different parts.

For structured records (delimited, JSON or key=value), the fields that tell kinds of event apart are chosen once, for the whole survey.
A field named like one (e.g. `type`, `action` or `event_id`) is chosen without asking; otherwise, fields with a few short values that repeat are put to you in a short form, with _All one kind of event_ and a field of your own naming as answers.
Times, by name or as epoch values, are never offered as such fields.
On an aggregated feed, once the field saying the source is set, kinds are told apart within each source type instead, and the survey doesn't ask.
The survey also looks for a field that says which source each record came from, and asks you if it finds one (see [Aggregated feeds]({{< relref "aggregated-feeds#how-it-starts" >}})).

Where a part is left only partly read, the agent tells you how far it read and about how many records the part holds, and asks you in a short form how much further to go:

* **Stop here**: The part isn't asked about again.
* **Read 10,000 more**: Reading carries on from where it stopped, without counting any record twice.
* **Read to the end**: This is offered while the parts have no more than 500,000 records left.
* Your own words, e.g. _"another 5,000"_ or _"up to 30,000"_.

A stream that a call can't read further (records over several lines, or more than a call reads) is put to you too: stop and accept it as read, or have records further in stepped first.
If the survey can't be completed and you want to go ahead with what it has read, say so: the agent confirms with you, and the survey counts as complete as far as you chose, until it reads on.

The survey is complete once every such part has been read whole, or you have chosen to stop it.
Until then, the agent can't create a processor filter for the build.

Streams deleted since the survey read them no longer count as read, and any kind of event seen only in them is surveyed again.
A feed that is deleted and made again owns the streams filed under its name: the agent can use them, and notes that they exist when it makes the feed, in case you meant to start afresh.

Where a sample is read only part of the way into a stream, the translation's sample check also checks the records the survey found further in, if they are one record a line.


### Classifying the Kinds of Event

Before the translation is drafted, the agent lists each kind of event that your documentation doesn't cover, and proposes what each one is, with its confidence: its action element, action, outcome, who acted and what was acted on.
Each proposal is checked first, so you aren't asked to confirm an action or outcome that the schema won't accept, or a field the records don't hold.
This step isn't needed for a discovery build, or once the build has a translation.

The proposals are shown a set at a time, up to ten of one confidence, high first, then medium, then low:

* **High-confidence proposals** are shown as one table.
* **Medium- and low-confidence proposals** are each shown under a numbered heading, with a record as the sample has it and a table of what the proposal says.

You answer once for each set, with _Accept all_ or your amendments in your own words, naming the numbers shown.
Say to leave a kind untranslated and it isn't put to you again, and a rule still translating it is warned of.
A kind you reject stays out of later rounds, for the agent to ask you about.

A kind you say to drop becomes a _drop rule_, which writes no Event and is named with a short plain label rather than a `TypeId`.
Drop rules are listed in a section of their own (_Drop rules (not translated)_) and counted apart in the answer, e.g. _Accept all 2 event types and 1 drop rule_.
The catch-all's summary says how many of the records left over become `Unknown`, and how many the mapping's drop rules drop.
Records the mapping drops before any event rule runs are counted apart, in each event type's row, and aren't counted as the type's.

Every count reads each condition three ways: it holds, it doesn't, or it can't be told from the sample (e.g. a condition on a field the sample's records don't settle).
Records a condition can't be told on are counted apart as _may be_, with why (e.g. _3 may be (a condition on Action can't be checked here)_), never as 0 or as `Unknown`.
Records whose held values can't be parsed, and that no event type recognises, are counted among the uncatalogued records, as processing writes them as `Unknown`.

Once you confirm the catch-all, it stays confirmed while a later change leaves no more records uncatalogued; a new shape of record, or more records of one, puts it to you again.

Where the sample cuts a long value short (at the parser's `stringTruncateLength`) and an event type's source type field is read inside it, the event type is refused, as the pipeline would pass those records over untranslated.
Keep the long values whole, or read the source type from a field outside the long value.

Each event type's description is written into every Event of its type, so it says what happened, never a count of records or a note about the build.

Each event type also has a _timeline role_, which activity timelines use: whether it marks the user as active or idle (e.g. a logon or a screen lock), opens or closes something (e.g. a process starting or ending), is an action of its own, or starts or ends a period the user was in (e.g. a remote session or being on site), which says nothing of whether they were active.
The role comes from the event's action element and action where they settle it, and the set's form asks you only for the rest (an `Unknown` event, an element the schema doesn't have, an `Authenticate` or `Process` whose action the schema's table doesn't name, and any type that marks a window gaining focus, which no element of the schema says), listing the roles given so you can change them.
A connect and disconnect are filled in as the start and end of a remote session; a door's enter and leave, or a device inserted and removed, are asked as the start and end of a period of the kind you name.

The kinds usually come from a field that names them, which may have up to 200 values, each with a rule; past 64 values, they must repeat across records.
For CEF and LEEF, they come from the header's event name.
A kind told apart only by its format is a _catch-all_ when its records are that format's leftovers, or say what happened in free text.
A catch-all is rated medium at most, can't be proposed as `Unknown`, and shows how many records it covers.

Where records say what happened in free text, the agent can propose kinds told apart by a pattern, which is checked against the records: it must match some of them and overlap no other pattern, and what the patterns leave is shown to you.
If nothing tells the records apart, the agent refines the Data Splitter, or you confirm in a form that they are one kind of event.

What you confirm is kept in the build's source notes, of which a build has one document.
The notes can also hold what the agent knows of a source itself, each note marked as such with a confidence.
Low-confidence notes are listed for you to review first, and the field documentation says when a meaning is the agent's knowledge rather than the vendor's.

If the mapping later translates a confirmed kind differently (as another action, as `Unknown`, or not at all), each build warns of it, and saving shows you a table of the differences.
You then choose to keep the mapping's change, which isn't asked again, or to follow what you confirmed, in which case nothing is saved.


### The Field Mapping

Once the kinds of event are confirmed, the agent drafts the field mapping from them: a rule for each way of recognising an event type, then the catch-all for the records left over.

* **Rule names**: Each rule is named after its event type's `TypeId` in snake case (`search_query` for `SearchQuery`).
  A second way of recognising the same event type is named by what tells it apart (e.g. `search_query_qa`), or else numbered (`search_query_2`), so it doesn't read as an event type of its own.
  When the build's translation is drafted again, its rules keep the names they already have, the catch-all's included.
* **New rules**: A rule added to the mapping goes before the catch-all, which a rule after it would never reach.
* **Drop rules**: The drop rules you agreed are kept when the translation is drafted again, ahead of the catch-all, so they still drop only what no event type recognises.
* **Generator**: A field is drafted as the `EventSource/Generator` only where it is filled in the records of every catalogued event type.
  Otherwise the constant stands, and a note names the event types whose records lack the field.

Some JSON values hold lists that aren't one thing each:

* **A name/value list** (items each a setting's name and its value, e.g. `[{"Name": "From", "Value": "..."}]`) is written as a `Data` element for each pair, named by the pair's name.
  A pair whose name means an element of the schema is placed there by its name instead, e.g. a `Name` pair at `Configuration/Name`.
* **An old/new list** (items each a property's name, its old value and its new value, e.g. `[{"Name": "DisplayName", "OldValue": "Sam T", "NewValue": "Sam Taylor"}]`) is the Before and After of an `Update`: each property is `Data` of the object changed, its old value in `Before` and its new value in `After`.
  A property whose name means an element is placed there by its name, in both.
  The agent proposes which key holds the old value from the keys' names (e.g. `old`, `previous` or `before`), and asks you to confirm it.

A field placed in an element isn't also written as `Data`, as the element holds it, unless the rule asks for both, or the placement may lose the value on the way: a transform, or any map (several values mapped to one, a default for the values it doesn't name, or no element for them).
Then the original value is kept as `Data` beside the element.
A time format, lookup, dictionary or default alone gives the field in the element's terms, and takes the place of its `Data` copy.

Some fields hold text of their own:

* **JSON held as text** (e.g. `event.original`) is read for its keys, as is JSON held in one of those keys, and the text is kept whole as `Data` too.
* **A document held as XML**, such as a message's HTML body, a mail, or text whose elements differ from record to record, isn't structured data: it is kept as one `Data` value, its parts unread.
  A field beside it naming the format decides (e.g. a `ContentType` of `html`); otherwise its HTML elements, or how alike its structure is from record to record, decide.
  Where the agent can't tell, it judges from what it knows of the source (a SOAP envelope is structured data) or asks you.
  Its parts are mapped only if you ask.


### Fields No Rule Reads

A sample can't promise to hold every field, so processing reports what the sample lacked.
A translation from a Data Splitter or JSON logs a warning, once a stream, naming each non-blank field that no rule reads.
These warnings don't stop a clean step.

A build's plan has a step after processing that lists these fields, with the raw streams holding them, and stays to do until you have decided on each.
You either have a field mapped, after which the streams holding it are reprocessed, or left out, after which it isn't reported again.
Error streams already written keep their lines until their raw streams are reprocessed.

To turn the check off for a translation, set the XSLT's `log_unmapped_fields` variable to `false()` in Stroom's editor, which later saves by the agent keep.


### Drafting the Index

An index plan keeps a field that no event read holds, if the translation that wrote the Events writes it, as a sample can't show that a field is never set.
Where the translation doesn't write it either, you choose to leave the field out, have the translation write it, or keep it.
The documentation lists such fields as _Not seen in the sample_.

Fields you ask for go in before the tool's own: one reading a path alone takes that path, and one named as a planned field replaces it.
If a name would be both a value and an object holding another field, the tool's own field is renamed and the draft kept.
A clash between fields you gave, or the convention's own, is refused, naming where each came from.
Under ECS, the agent asks you about each name outside ECS.

An Elasticsearch index template the agent proposes matches exactly the index name, each variable in it as `*`, so a template for `acme-events-v1` doesn't also cover `acme-events-v10`.
Checking a template you give warns, without stopping you, of a pattern ending in a digit then `*`, and of another agreed template on the same cluster whose patterns cover the index at the same priority, which Elasticsearch would refuse or apply wrongly.


### An Index That Already Exists

Before a build's first sample run into Elasticsearch, the agent checks whether the index name already holds documents, and stops if it does.
It checks again whenever it is told the index was dropped, and warns you early, when the index template is agreed.
A production index (one a pipeline outside the build writes to, or an index document outside the build names) is never processed into or put up for dropping: a new version gets an index name of its own (see [Changing production pipelines]({{< relref "editing-pipelines#changing-production-pipelines" >}})).

The agent's reply lists each data stream and index your cluster admin must delete before indexing, with the `DELETE` request for each, for them to run by hand.
Alternatively, choose another index name.
An alias is listed by the data streams and indices it points at, and an index name with variables (e.g. `ecs-acme-{year}`) is checked against every index it could match (`ecs-acme-*`).

An empty index, or a cluster that can't be reached or read, doesn't stop processing, but the approval notes it.
The check needs Read permission on the pipeline's {{< stroom-doc "ElasticCluster" >}} document.


### Enriching Records from Context Data

Some sources send, with each file of events, context data describing them in the Context child of each stream part, e.g. message templates, flag names or the names of codes.
The agent reads it only when you ask, e.g. _"Look up the keywords and opcode from the context, and render the description from its template"_, as the survey never looks at context data.

1. **The sample**: Give the sample with its context, or a zip of `NNN.dat` and `NNN.ctx` pairs for a stream of several parts, each with its own context.
1. **The proposal**: The agent reads each part's context entries (XML, or JSON as an array of objects, JSON lines, or one object wrapping its entries) and its records, and finds the key: up to three entry fields whose values pick out one entry for most records, with the record fields that match them and the match rate.
   It then previews what each output would write for sample records, before and after, as a table: an entry's value as it is, a template with numbered placeholders filled from the record's values, or a bit mask written as the names of the flags it holds.
1. **Your agreement**: You confirm the key, its match rate and the outputs in a short form.
1. **The loader and lookups**: The agent builds a context loader pipeline from your context loader template (Stroom's standard is `Context Data`), and adds the lookups to the translation's field mapping, with the events pipeline reading each stream's own Context child.
   Nothing is processed first: each part's lookups read that part's own context as the stream is processed.

Stepping warns of a record whose key finds no entry, a placeholder left unfilled, and set bits that no name covers.


## Discovery Indexes

A discovery index holds raw data (JSON, delimited text or XML) as it is, in Elasticsearch, with no translation, for exploring what a source holds, e.g. _"Index the raw ACME JSON so I can see what's in it"_.
The source can be a feed already holding raw data, or a sample.

1. The agent asks you, in one message: the cluster, the index's name (e.g. `stroom-discovery-acme-v1`), the discovery pipeline template, the field holding each record's time (and its format, unless ISO 8601 or epoch milliseconds), any stream meta to add, fields to leave out, and an example index template from a sibling index, if there is one.
   If records hold times in several fields, you choose which is the time stamp.
1. Delimited text first gets a Data Splitter naming its columns.
1. The agent drafts the index: only `StreamId`, `EventId` and `@timestamp` are mapped; Elasticsearch maps the other fields itself as documents arrive, and a JSON object held in a string is also indexed parsed, as `<field>_json`.
   The index template it proposes is permissive (strings as keywords, a limit on fields, malformed values ignored), and is a data stream when every sample record has a time stamp, a plain index otherwise.
1. You agree the template, and apply it to Elasticsearch (or have your cluster admin do so); the agent never writes to Elasticsearch.
1. The indexing pipeline is made from a discovery template, the samples are indexed, and the agent verifies them with test searches through Stroom, then documents the index.

The pipeline inherits from one of your discovery templates, which the agent finds only once you have [configured where they are]({{< relref "configuration#where-the-agent-looks-for-templates" >}}), as Stroom's standard templates include none.
Only when Stroom has none does the agent offer to build a discovery pipeline of its own (a parser for the input, one record a split, the XSLT, a JSON schema filter and the Elasticsearch indexing filter), which you confirm in a form, as a last resort.


## Reference Data

A table to look values up in, such as users, assets or event codes, is a reference data build of its own, e.g. _"Load the asset list in stream 789 as reference data"_.
Its plan has a feed, the sample, a text converter, a reference data pipeline that is stepped and processed, and documentation, with no translation, Events or index.

The reference data pipeline's processor filter is created disabled: enable it on the pipeline's **Processors** tab, and the agent waits for the table to be processed.

An events pipeline whose translation looks values up in a table that hasn't been processed yet is stepped only once it has: Stroom remembers a lookup that found nothing for 10 minutes, so stepping sooner would show every lookup missing.


## What You are Asked

The agent asks you when something is yours to decide: the source's name and feed, which samples to use, how to map fields it can't place, which event-logging version to write, whether to keep a field you edited by hand.
It also asks, in a form where the chat can show one, how much of each stack trace to keep, where a missing time or date comes from, which time zone the source writes in (or which field gives each record's zone, and what any zone abbreviation means), and whether records whose time won't parse get the received time.
Where your environment holds its own fork of the event-logging schema, you choose the schema first and then its version, and the versions are offered newest first (by version number), so the newest is the default.
When one feed carries events from several products, the agent asks for each product's system name, or whether they are one system, rather than giving every event the same name.
The system name and environment are yours to give: the translation can't be saved while either is a placeholder, and once given they are kept with the build and change only if you say so.

The agent doesn't ask again for answers it has recorded, such as the indexing backend and field naming, whether to split a domain off a user's Id, and which values stand for none.
The answers a draft asks for (the time zone, where a missing time or date comes from, how much of each stack trace to keep, and which key of an old/new list holds the old value) are kept with the build too, so drafting the translation again doesn't ask them again; the draft's notes say so, and how to change one.
Where a value that stands for none is in the only fields `EventSource/Device` is written from, leaving it out isn't offered on its own: you keep it as written, or leave it out with the Device taken from the sender's name or address.
A stand-in in the only fields of another required element is kept as written.

Some things are left for you or the agent to decide in the field mapping.
A format with no time or host of its own is named in the draft's notes, and the agent doesn't invent a constant for it.
A kind of event drafted as `Unknown` still needs its action element chosen.
Where a record names several users, the agent decides kind by kind who acted, and a field holding addresses is never the event's user.

Changes that create or move documents, or start processing (a new feed, pipeline or processor filter, reprocessing, promotion), ask you first in a short form.
Saving the build's own drafts (an XSLT, a text converter, documentation) doesn't, as those stay in the build folder until promotion, even once the chat has read data (see [Approvals]({{< relref "../ask-stroom-ai/using-the-chat#approvals" >}})).

Steps only you can take (enabling the processor filters promotion hands over, applying an index template to Elasticsearch) are given as buttons or requests for you to carry out: the tools never write to Elasticsearch.


## Sample Data

Give samples as text in the chat, as streams already in a feed, or as files on your machine.
For files, the agent gives you a command to run in your terminal, which posts each file to Stroom as you (with your API key, from the `STROOM_API_KEY` environment variable); your key is never put in the chat or the command.
The commands post to Stroom's MCP endpoint (`/mcp/upload`), so they need the endpoint turned on, the _Use MCP Tools_ permission and an API key; without those, upload the files on the feed's **Data** tab instead.
The commands must be run within 15 minutes (by default); any Stroom node can take them, even after a restart.

Samples are read as the stream holds them:

* **Stream text as it is**: Text read from a stream reaches the profile, the survey, the event type catalogue and the draft mapping exactly as stored, its backslashes and escapes included, so JSON held as escaped text in a field (e.g. a stack trace in an exported event) is read as the data has it.
  JSON arrays and wrapped records are kept as the stream holds them.
  A refusal for text that isn't valid JSON names the stream, part and line it is in.
* **Blank parts left out**: A stream part with no text is left out of the sample, and a note names it.
  A sample with no text at all is refused.
* **Text escaped twice**: Text the model sends as a sample (rather than a stream) that looks escaped twice, e.g. one line holding literal `\n` where its records should break, is refused with what to send instead, never repaired, as a repair can't tell the model's escaping from the data's own.
  One-line data whose backslashes are its own, such as Windows paths, is read as it is.

{{< note >}}
Uploading a stream's data on the **Data** tab as a plain file keeps none of its original Meta (receipt headers) or Context: it gets only the attributes typed into the upload's Meta box, plus `RemoteFile`, `Feed`, `Type`, `UserAgent` and `UploadedBy`.
A translation that reads a value with {{< xslt-func-link "meta" >}} (e.g. a system or file name) then gets nothing, so use the feed's own streams as samples, or upload a zip of the stream's parts.
{{< /note >}}


## What You Need

* A [tool policy]({{< relref "../agent-tools/tool-policies" >}}) granting you read and write tools in the Content, Processing and Indexing categories (the default policy grants read-only tools).
* Permission to create folders in `System/MCP Workspace` (or the configured build workspace folder).
* _Pipeline Stepping_, to step samples through the pipelines.
* _Data - Import_ and Edit on the feed, to upload samples.
* _Manage Processors_, and permission to create the destination folders, to promote the build.
