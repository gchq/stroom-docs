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
Events already in Stroom | An index of them | Only the indexing stage
Raw data (JSON, delimited text or XML) | To see what it holds, before or instead of writing a translation | A [discovery index](#discovery-indexes)
A table to look values up in (users, assets, codes) | Reference data, on its own or for a translation's lookups | A [reference data build](#reference-data)
Events in Stroom | Sent on to ArcSight | CEF output
A pipeline in production | To fix or change it | A new version or working copy (see [Editing pipelines]({{< relref "editing-pipelines#changing-production-pipelines" >}}))

Each build is started as one kind (events, discovery or reference), and its plan then follows that kind of work from the start.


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
1. **The events pipeline**: A feed, the samples uploaded to it, a pipeline from one of your pipeline templates, and a translation XSLT generated from a field mapping the agent drafts and you agree.
   Every record of the samples is stepped through it, processing is started, the Events it writes are checked against the event-logging schema, and the source's notes and documentation are written, with its field mappings.
   The agent can't start indexing or promote the build until the pipeline's documentation is written, and the build's status shows the documentation as pending until then.
   The agent asks about indexing (the backend, cluster, index template and field naming) only once the build has Events.
   If you say to leave indexing (or another stage) for later, the agent records it and doesn't press on with that stage.
1. **Indexing**: An index plan drafted from the Events (following a field convention such as ECS where you want one), the index document, and an indexing pipeline, verified with test searches, and documented.
1. **CEF output** (if you want it): A CEF mapping of the Events, a pipeline for it, stepped and documented.
1. **Promotion**: The build's layout is shown as a tree for you to confirm, then its new documents are moved into place, working copies of documents already in production are written back over them (after a backup), and the build's processor filters are handed over disabled, for you to enable.


### Pipeline Templates

The events pipeline inherits from one of your translation pipeline templates, never a copy of one.
If no template has the parser the samples need, the agent offers a template with its parser replaced by the right one (e.g. an XML fragment parser for XML fragments).
Only when Stroom has no translation template at all does the agent build an events pipeline of its own, made as Stroom's standard Event Data templates are, as a last resort.


### Text Formats

For text that isn't XML or JSON, the agent writes a {{< glossary "Data Splitter" >}} from a description of the format (delimited, regular expression, key=value, or syslog), never by hand first.
It is run on the samples, and through Stroom's own Data Splitter parser, which must read the samples as the agent expects before the Data Splitter is saved.
Its read buffer is sized for the longest record in the whole of the sample streams, not just the part the agent profiles, as a record longer than half the buffer is lost.
For delimited text, the Data Splitter isn't saved while any record has more cells than the header (usually a value holding the delimiter, which needs a quote), or while a quoted value spans lines that the Data Splitter would split into separate records.

The agent tells these formats apart: RFC 3164 and RFC 5424 syslog, CEF (with or without a syslog header), LEEF, key=value lines, and timestamped text in several time layouts (ISO 8601 with a space or `T`, bracketed, Apache and US).
Beyond the shapes it detects, the agent writes the Data Splitter itself, and it is checked against the samples and Stroom's parser in the same way before it is saved.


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

Quoting is read correctly or kept, not lost: escaped quotes inside quoted values (`msg="said \"hi\""`), quoted values holding `=` or `|`, Windows paths, single quotes, and CEF's escaped `\=` and `\|`.
A key=value line with an unclosed quote is kept whole as `unparsed`.

If a message field has the same name as a syslog header field (e.g. Palo Alto's `app` and the syslog `app`), Stroom keeps both, and the field mapping reads the message's value by its position (`data[@name='app'][2]`).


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


### An Index That Already Exists

Before a build's first sample run into Elasticsearch, the agent checks whether the index name already holds documents, and stops if it does.
It checks again whenever it is told the index was dropped, and warns you early, when the index template is agreed.

The agent's reply lists each data stream and index your cluster admin must delete before indexing, with the `DELETE` request for each, for them to run by hand.
Alternatively, choose another index name.
An alias is listed by the data streams and indices it points at, and an index name with variables (e.g. `ecs-acme-{year}`) is checked against every index it could match (`ecs-acme-*`).

An empty index, or a cluster that can't be reached or read, doesn't stop processing, but the approval notes it.
The check needs Read permission on the pipeline's {{< stroom-doc "ElasticCluster" >}} document.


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

Some things are left for you or the agent to decide in the field mapping.
A format with no time or host of its own is named in the draft's notes, and the agent doesn't invent a constant for it.
A kind of event drafted as `Unknown` still needs its action element chosen.
Changes that create or move documents, or start processing (a new feed, pipeline or processor filter, reprocessing, promotion), ask you first in a short form.
Saving the build's own drafts (an XSLT, a text converter, documentation) doesn't, as those stay in the build folder until promotion, even once the chat has read data (see [Approvals]({{< relref "../ask-stroom-ai/using-the-chat#approvals" >}})).

Steps only you can take (enabling the processor filters promotion hands over, applying an index template to Elasticsearch) are given as buttons or requests for you to carry out: the tools never write to Elasticsearch.


## Sample Data

Give samples as text in the chat, as streams already in a feed, or as files on your machine.
For files, the agent gives you a command to run in your terminal, which posts each file to Stroom as you (with your API key, from the `STROOM_API_KEY` environment variable); your key is never put in the chat or the command.
The commands post to Stroom's MCP endpoint (`/mcp/upload`), so they need the endpoint turned on, the _Use MCP Tools_ permission and an API key; without those, upload the files on the feed's **Data** tab instead.
The commands must be run within 15 minutes (by default); any Stroom node can take them, even after a restart.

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
