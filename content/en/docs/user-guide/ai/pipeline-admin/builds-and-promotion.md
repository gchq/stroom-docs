---
title: "Builds and promotion"
linkTitle: "Builds and promotion"
weight: 15
date: 2026-10-31
tags:
  - ai
  - pipeline
  - feed
description: >
  What the agent changes in Stroom, what a build folder holds, how to review a build, and what promotion does.
---

Everything the agent's pipeline tools make is made in a _build_ (see [How a build works]({{< relref "onboarding#how-a-build-works" >}})).
This page is for whoever reviews and promotes builds: what the agent can and can't change, what a build holds, and what promotion does.


## What the Agent Changes

* **It acts as you.**
  Every tool runs as the user who asked, through Stroom's own services, so Stroom's permission checks apply (Create in a folder, Edit on a document, _Manage Processors_ for processor filters) and the agent can do nothing you couldn't.
* **It creates only in the build folder.**
  New documents are made in a folder of their own under the build workspace folder (`System/MCP Workspace` by default).
  It changes only documents it made there.
  A promoted pipeline, and the code it runs, is changed only by a new version made in the build and promoted beside it; only documentation is changed through a working copy, written back when you approve promotion (see [Changing production pipelines]({{< relref "editing-pipelines#changing-production-pipelines" >}})).
* **What it never does:**
  It never writes to Elasticsearch (index templates and index drops are given to you, or your cluster admin, as requests to run), and never writes into, empties or puts up for dropping a production index.
  The only indexed data it removes is a build's own Lucene index, emptied before its streams are reprocessed, once you approve.
  The only streams it deletes are its own test feeds', when it tidies up after promotion (see [Tidying Up](#tidying-up)).
  XSLT it saves may not call {{< xslt-func-link "http-call" >}}, {{< xslt-func-link "fetch-json" >}} or {{< xslt-func-link "ask-ai" >}} unless the XSLT it replaces already does (code your site wrote by hand, which it keeps: see [Calls Outside Stroom]({{< relref "hand-edits#calls-outside-stroom" >}})), and calls {{< xslt-func-link "host-name" >}} or {{< xslt-func-link "host-address" >}} only once you agree.
  Processor filters for anything other than a build's own events (or records) or indexing pipelines are created disabled, for you to enable.


## What a Build Holds

* **Its documents**, in subfolders by role (Events or Records, Indexing, CEF, Reference), with its feeds, notes and records at the top.
* **Tags**: everything the agent made carries the tags `mcp-generated` and `mcp-managed`, and an XSLT generated from a field mapping also `mcp-kept-mapping`.
  Promotion removes `mcp-managed`, so `mcp-generated` still finds everything the agent made after it is in production.
* **The build record**: a {{< stroom-doc "Documentation" >}} document named `Build record`, which holds what the build knows about its documents between calls: which are new versions or working copies of production documents, which are test feeds and test indexes, which code has stepped clean, been verified or validated, which feeds' samples are files on your machine, and answers you gave, such as the system name, environment, and indexing backend and naming.

For example, a build onboarding the ACME firewall logs to an index:

{{< stroom-tree "System" >}}
  {{< stroom-tree "MCP Workspace" >}}
    {{< stroom-tree "acme" "The build folder" >}}
      {{< stroom-tree "Events" "The translation pipeline and its code" />}}
      {{< stroom-tree "Indexing" "The indexing pipeline and the index" />}}
      {{< stroom-tree-doc "Feed" "ACME-FIREWALL-EVENTS" "The build's feed" >}}
      {{< stroom-tree-doc "Documentation" "Build record" "What the build knows about its documents" >}}
    {{< /stroom-tree >}}
  {{< /stroom-tree >}}
{{< /stroom-tree >}}

A document's build is the folder it is in.
{{< warning >}}
Don't move or rename anything in a build folder, or edit the build record: the build loses track of it.
{{< /warning >}}

{{< note >}}
A build that works from a feed's existing streams processes them where they are, writing its Events to a test feed of its own (`<FEED>-MCP-TEST`, or the next free name), so production Events aren't touched.
The test feed is never promoted, and the promoted pipeline writes to the feed as before.
Error streams are written into the input's feed, so they appear in the production feed beside its raw streams.

In the same way, a build's new version of a production Lucene indexing pipeline writes to a test index in the build (`<INDEX>-MCP-TEST`), with the production index's settings and fields, so a build never writes into a production index.
The copy points at the test index as soon as it is made.
At promotion the test index isn't promoted, and the new version is pointed at the production index, which gains any fields the plan adds.
A new version of an Elasticsearch indexing pipeline writes to a new index of its own (e.g. `acme-events-v2`), promoted beside the old one.
Its Elastic Index document keeps the original's field settings, including each dense vector field's embedding model, nearest-neighbour count and rerank settings, and the original's own rerank settings.
The index template proposed for it keeps the original index's dense vector fields as they are mapped (their dimensions, similarity and index options), though the index plan doesn't write them, and no planned field is named after one.

Test feeds, test indexes, and the `-VERIFY` dashboards that search only test indexes, are [tidied up](#tidying-up) after promotion.
{{< /note >}}


## Reviewing a Build

Ask the agent where a build stands (e.g. _"What's left to do on the acme build?"_): every step of its plan is shown as done or to do, read from what the build holds, with what is next.
Every change the agent makes in a build also says what comes next.
A build name the workspace doesn't hold is refused, naming the builds you have there.
Once a build is promoted, its status says so, even where documents remain in the workspace that promotion left there on purpose (e.g. the build record, the survey, or a document you asked to keep).

Before you approve promotion, check:

* the pipeline's latest code stepped clean on the samples, and its Events validated;
* for an index, that its test searches passed for the indexing pipeline's latest code;
* the documentation is current (the agent rewrites it after a change of its own);
* for Elasticsearch, that the index template you agreed is applied to the cluster.

The agent verifies an index with test searches whose expected counts come from the Events themselves, never from the index, which would only check the index against itself.
A verification holds only while the streams it searched are all the build's current Events: after the Events are reprocessed, the plan's next step is to index the new Events.
Until indexing is verified, the agent doesn't propose a dashboard for the build's index, and names the step that is left instead.

After an Events reprocess, a search of the index shows none of the replaced events until the new Events are indexed, as a search checks each hit's stream and reprocessing deletes the Events it replaces.
This is expected, not a broken index or query.

Errors you have agreed are harmless (e.g. a lookup miss for accounts the reference data doesn't hold) are recorded, once you confirm them in a form, with your reason, in the pipeline's documentation, so they aren't raised as problems again (or put to you twice).
Records the translation keeps as `EventDetail/Unknown` are not errors: they are agreed rule by rule when the XSLT is saved, after the agent has shown you in the chat which records they are and what they hold, including any [kinds you classified]({{< relref "onboarding#classifying-the-kinds-of-event" >}}) among them.


### What the Checks Cover

The checks read a sample of a large stream, and the agent shouldn't claim more coverage than they had:

* **Events checks and summaries** read a block at a stream's head and the rest spread over what follows, rather than only its start.
* **The sample check** names any rule with conditions that none of its records reached.
  A translation XSLT is never saved unchecked: given no sample, it is checked against the build's own sample streams, and a check that read no record is a problem, not a pass.
  For an XML sample, an extraction matching none of the first 200 records is checked against the rest before it is called a problem.
* **The build's Events streams** are those showing what its translation writes now.
  Streams made from a raw stream since deleted, or before the XSLT was last saved, are listed as left out, with why, and aren't used.
* **Quality checks on Events** also flag identifiers with stray punctuation at an end (e.g. `frank.`), and values that run on into the next field.

A whole-feed coverage review, once the feed is processed, finds what the sample missed from the Error streams alone, however large the feed:

* **Records no rule matched** are logged a line a record.
* **Records kept as `Unknown`**, and those taken by a _catch-all_ rule (one taking what earlier rules leave), are logged once a stream for each kind, as `Kept as Unknown by rule` or `Caught by rule`.
  The agent checks caught kinds against those you classified, and puts a new one to you.
  Kinds you agreed to keep as `Unknown` need no rule.

Stroom writes at most 1,000 lines of each severity to an Error stream, so the review names any stream that reached this limit, as its counts are short.


## Hand Edits

You can edit an XSLT the agent generated in Stroom's own editor.
The agent keeps your edit: a later change of its own that would undo it is refused, and the agent then, with your agreement, carries your edit into the field mapping it generates from (`rebuild_mapping`, proved on the sample) before making its change.
Where its change and your edit touch the same field, you are asked whether to keep your edit or use its change.
An edit no field mapping can hold (e.g. an `xsl:iterate` building a list of users) is yours to keep or drop.
See [Hand edits]({{< relref "hand-edits" >}}) for the details.

Each generated XSLT's Documentation tab holds its version history: who changed it, when, whether by the agent or by hand, and what changed.
A build's changes show there as _Unreleased_ rows until promotion turns them into one version.


## What Promotion Does

Promotion first shows you the build's layout as a tree of the destination folders (new folders marked, documentation to be written back, documents left in the workspace, and what is tidied up afterwards), for you to confirm in the chat; then it asks for your approval in a short form bound to that layout.
Documents with no destination are named all at once, for you to say where they go.


### Where Documents Go

Promotion lays a build out by role, then by version: each role's documents go in `<feed>/<Role>/V<x.y>`, where the role is Events (or Records), Indexing, CEF or Reference, and the version is the one in the pipeline's name.
The agent names a first version's pipelines with `V1.0` (e.g. `ACME-FIREWALL-V1.0-EVENTS`) unless you name them otherwise, and a pipeline whose name has no version goes in `V1.0`, with a warning in the layout.
For example, the ACME firewall feed, with a second version of its translation promoted later:

{{< stroom-tree "Feeds" >}}
  {{< stroom-tree "ACME-FIREWALL-EVENTS" "The source's own folder" >}}
    {{< stroom-tree-doc "Feed" "ACME-FIREWALL-EVENTS" >}}
    {{< stroom-tree "Events" >}}
      {{< stroom-tree "V1.0" >}}
        {{< stroom-tree-doc "Pipeline" "ACME-FIREWALL-V1.0-EVENTS" >}}
        {{< stroom-tree-doc "XSLT" "ACME-FIREWALL-V1.0-EVENTS" >}}
        {{< stroom-tree-doc "Documentation" "ACME-FIREWALL-V1.0-EVENTS" >}}
      {{< /stroom-tree >}}
      {{< stroom-tree "V1.1" "A later build's new version" />}}
    {{< /stroom-tree >}}
    {{< stroom-tree "Indexing" >}}
      {{< stroom-tree "V1.0" >}}
        {{< stroom-tree-doc "Pipeline" "ACME-FIREWALL-V1.0-INDEXING" >}}
        {{< stroom-tree-doc "ElasticIndex" "acme-firewall-v1" >}}
      {{< /stroom-tree >}}
    {{< /stroom-tree >}}
  {{< /stroom-tree >}}
{{< /stroom-tree >}}

* **A pipeline's documents go with it**: its XSLTs and text converters, its reference data loader, its index document, the documentation of each, and the dashboards that search its index.
  Shared documents it only refers to (e.g. a Kafka configuration) aren't moved.
  The feed itself (and an aggregated feed's registry and source notes) goes in the feed's own folder, outside the version folders.
* **Each role's location**: The review asks you, in one form, where each role goes, each choice the full folder its pipeline would go in (e.g. `System/Feeds/Endpoint/Events/V1.0`): where the sibling feeds keep that role's pipelines (proposed), the feed's own location, or another folder you type.
  A folder you type must be a folder path, or the name of a folder in `System`; anything else is asked again, saying why.
  A role kept elsewhere (e.g. every Elastic Index under `System/Elastic Indices`) goes in `<that folder>/<feed>/V<x.y>`, with no role folder.
  For a feed already in production, giving the feed's own folder places every role in it.
  Your answers are kept with the build, so the approval lays out what you reviewed, and a correction you give later replaces them.
* **A folder of the source's own**: Where the feed's folder is a parent of other sources' folders (each source in a subfolder of its own), the build's documents go in a folder of the source's own, `<that folder>/<feed name>`, rather than straight into the parent.
* **A new version** goes in a version folder beside its predecessor's (`Events/V1.1` beside `Events/V1.0`), in the same role location unless you change it in the review.
  Production laid out in some other way is never moved: the new version goes beside its predecessor.
  A document that goes with a new version's pipeline but is still named for the previous version (e.g. an XSLT named `V1.0` beside a `V1.1` pipeline) is promoted under the name for the pipeline's version, and the layout warns of the rename.
* **Templates**: The review says which template each pipeline inherits from, and flags one whose template differs from its predecessor's or its siblings', or that supplies an XSLT of its own where its template has one.
* **Only what is used**: Only what the build's pipelines use is promoted (through their properties, reference lookups, XSLT imports and dictionaries).
  A document nothing uses, such as a Data Splitter the build replaced, stays in the build, and the layout lists it as not promoted.
* **Never promoted**: The build record, a survey document, and the build's test feeds, test indexes and the `-VERIFY` dashboards that search only them.
* **Described in place**: A build that [describes a translation in place]({{< relref "existing-translations#describing-it-in-place" >}}) promotes only the new documents it made (an index, a forwarder), and shows the pipeline it describes as _described in place, not promoted_.
  With nothing new, promotion is refused.

A build that started from an existing translation can't be promoted until its catalogue of event types is confirmed.
A build of several feeds makes one filter for each pipeline, covering all of them, with a switch-over from any old filters (see [Builds of several feeds]({{< relref "several-feeds#promotion" >}})).
Where the feed's common module or helpers have been edited by hand (see [Aggregated feeds]({{< relref "aggregated-feeds#shared-modules-edited-by-hand" >}})), the review reports them.


### Once Approved

* **New documents** are moved to their destination folders, created if they don't exist.
  Documents keep their UUIDs, so processor filters and references keep working.
* **Documentation working copies** are written back over their originals, after each original is backed up to the workspace's `backups` folder; a working copy with no changes is discarded.
  If an original was changed in production since its working copy was made, the approval form names it, who changed it and when, and that it is overwritten, with where its backup goes; if you decline, nothing is promoted.
  If a backup can't be made, the original is left as it is and the promotion stops.
* **Working copies of code** (a pipeline, XSLT, text converter or shared module) left by a build opened before new versions became the only way are refused, saying to make a new version instead.
* **Processing** is handed over: each promoted pipeline gets a processor filter for its feed, created disabled, unless it already has an enabled filter selecting what arrives.
  A document you asked to keep in the workspace stays there.
  For a new version, you choose first which streams its filter reads, for the feeds an earlier filter already selects: _From now on_ (recommended, the streams created from when the filter is made), _Everything_ (a backfill of the feed's history), or _From a date_ you give.
  The date is a day in your Stroom time zone preference, so the filter reads from your midnight; the question names the zone, and the result gives the time the filter reads from with its offset.
  From an MCP client without forms, the filter reads from now on, and the result says so.
* **Follow-on pipelines**: For a new version of an events (or records) pipeline, each promoted pipeline that reads its predecessor's Events (a CEF or indexing pipeline, say) gains a new filter, disabled, reading the new version's Events.
  Their existing filters are left as they are.
  A follow-on that would index the new version's Events into an index a promoted pipeline already indexes them into is passed over, and the result says so, so no Events are indexed twice.
  Before promotion, the build's status names these follow-on pipelines, for a coverage review of each against the new version's Events.
* **Tidy-up**: The build's test data is tidied up (see below).
* The build folder is removed if nothing is left in it.

The result repeats the layout, with a link to each destination folder and each production document updated in place, and the next steps.


### Tidying Up

Once the build is promoted, what it made only to test with is removed, unless you untick _Tidy up the build's test data after promotion_ in the approval form.
For each item, in this order:

1. A test feed's streams are marked deleted, as the **Data** screen's _Delete_ does; data retention purges them later.
1. A Lucene test index's shards are deleted on every node, as the **Index Shards** screen deletes them.
1. The documents are deleted: the `-VERIFY` dashboards, then the test index documents, then the test feeds.
   An Elastic Index document is deleted as a document only: its index on the cluster is never touched.

The review lists each item, with a test feed's stream count and size and a test index's shard count, and anything passed over with why.
Only what the build provably made is tidied: in the build's folder, made by the agent, not a feed the build works from, and used by nothing outside the build (checked again once the build is promoted).
A test feed holding sample files you uploaded stays.
A step that fails is reported, and that item's later steps are skipped; the promotion itself always stands.
Promoted documents, production feeds and their streams, the survey document and the build record are never touched.


## After Promotion

* Review each promoted pipeline and enable its processor filter on its **Processors** tab when ready.
  Enabled, a filter processes everything on its feed, existing data included.
* For a new version, the next steps name the new filters to enable, then, once the new version's output is right, the earlier version's filters to disable or remove.
  The agent never disables a filter itself.
  If an earlier version still processes the same feed, disable it first, or any streams both filters read (the whole of the feed's history, for a backfill) are processed twice.
* An index the build made that must start fresh is named, with the request to drop it (or to delete its shards), before its filter is enabled; otherwise it holds the build's events twice.
  Where its events pipeline was promoted too, enable the indexing filter only once the events pipeline's filter has processed the build's streams again.
* A production index is never put up for dropping or emptying.
  Where a new version's filter indexes into one (e.g. a source type joining a promoted group's index), it indexes only the new version's Events, none of which the index holds yet; but any history the new version translates again is indexed again beside the earlier events.
  That is yours to decide: you can limit the filter to new streams.
* Once promoted, a pipeline and its code change only through a new build: a new version, promoted beside it.
  Documentation changes through a working copy, written back by promoting again.
* In the chat, the agent may offer to write the choices you made during the build, and in earlier chats, into the feed's folder as standing instructions, so the next build follows them.
  It offers once, and only when it finds choices you have made the same way more than once; you review the proposal and apply it (see [Suggesting standing instructions]({{< relref "configuration#suggesting-standing-instructions" >}})).
