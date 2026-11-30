---
title: "Starting from an existing translation"
linkTitle: "Existing translations"
weight: 11
date: 2026-11-26
tags:
  - ai
  - pipeline
  - xslt
description: >
  Starting a build from a translation pipeline you already have, whoever wrote it: copied as a new version, or described in place.
---

A feed you onboard may already have a translation: one the agent built and promoted, one written by hand, or one from a content pack.
Rather than drafting a new translation and working out its kinds of event again, the agent can start the build from the one you have.
This is a kind of [onboarding]({{< relref "onboarding" >}}), so everything on that page applies as well.


## How it is Offered

Once the agent has [surveyed the feed]({{< relref "onboarding#surveying-an-existing-feed" >}}), and before it [classifies the kinds of event]({{< relref "onboarding#classifying-the-kinds-of-event" >}}), it looks for a pipeline that already translates the build's feed (one whose processor filter reads the feed's raw data), or, on an [aggregated feed]({{< relref "aggregated-feeds" >}}), the build's source type group.
It only offers one while the build has no translation of its own yet.

If it finds one, it asks you in a form how the build should start, saying what the pipeline is: for one the agent built, how many kinds of event it translates, with examples; for one it didn't, that its XSLT was written by hand, and who last changed it and when.
You choose one of:

* **Start from the existing pipeline (recommended)**: The build makes a new version of the pipeline and reads its translation back (see [Copying it as a new version](#copying-it-as-a-new-version)).
* **Describe it in place (no new version)**: The pipeline is left as it is, and the agent reads what it does, so you can document, index or forward its Events (see [Describing it in place](#describing-it-in-place)).
* **Draft a new translation**: The build carries on as for a new source, and the existing pipeline isn't used.

From an MCP client that can't show forms, the agent asks you in the chat instead.
Your answer is kept with the build, so it isn't asked again.

Asking the agent to change a translation (e.g. _"Change the ACME-EVENTS translation to map the new `src_zone` field"_) starts a build on its feed, which makes the same offer once the feed is surveyed.


### Which XSLT is the Translation

A pipeline can run several XSLTs, its own and those it inherits from its templates.
The agent tells each one's stage by what it reads and writes, and starts only from the translation:

Stage | What it does
-- | --
Pre-process | Records to records, before the translation, e.g. unpacking JSON held as text.
Translation | Records to Events: where the event-logging namespace first appears.
Decoration | Events to Events, after the translation, e.g. adding a user's details.
Output | Events to a form that a later XSLT reads, e.g. a flattener writing name and value pairs for an XSLT that writes Kafka records.
Indexing | Events to the documents of an index, or of another output.

Reading a field mapping back from any other stage is refused, naming the pipeline's translation.

Where a translation is fed by a pre-processor, the records it reads aren't the raw stream's.
Once you choose to start from such a pipeline, the agent surveys the feed again at the translation's input, and the survey of the raw records made before your choice no longer counts.

Where a build covers [several feeds]({{< relref "several-feeds" >}}), every feed is checked for a translation already reading it.
Where several versions of a pipeline read a feed, the newest is offered, saying which other feeds it serves and which other pipelines translate the build's feeds.


## Copying it as a New Version

Starting from the existing pipeline makes a new version of it in the build, as any [change to a production pipeline]({{< relref "editing-pipelines#changing-production-pipelines" >}}) does: a copy with the original's structure and settings, which runs on unchanged until you retire it.

1. **The copy**: The agent copies the pipeline as a new version.
   It isn't copied until you have chosen how the build starts.
1. **Reading the translation back**: The copy's XSLT is read back into a field mapping, and the kinds of event it translates into a catalogue of event types, each with the `TypeId` the XSLT writes, as it writes it.
   The XSLT as it is, and the one generated from the mapping read back, are then stepped over the sample, and the agent tells you how the XSLT ran: how many records it read, how many Events it wrote, and which records it dropped or translated as `Unknown`.
1. **Confirming the catalogue**: The event types read back are checked against the sample (records none of them recognises, event types the sample lacks, and records two event types recognise), and put to you as proposals, a set at a time, as [classifying the kinds of event]({{< relref "onboarding#classifying-the-kinds-of-event" >}}) does.
   Each set begins by naming the pipeline the build started from.
   Nothing is changed until you have confirmed the catalogue, and the build can't be promoted before then.
1. **Your change**: The agent then makes the change you asked for in the mapping, and the build carries on as any new version, stepping the samples, processing and documenting.

Where the original has no catch-all, the records none of its event types recognises are left untranslated, as the original leaves them, rather than becoming `Unknown`.

While the build starts from an existing pipeline, drafting a new translation is refused, so the mapping read back isn't lost.
The exception is an XSLT that can't be read back: the agent says so, and then drafts the translation anew into the copy.


### What is Read Back from a Hand-Written XSLT

An XSLT written by hand isn't laid out as the agent's own are, so it is read as the agent would lay it out, without changing what it does.
These are read:

* A template for each kind of event (e.g. `match="map[string[@key='action'] = 'login']"`), each a rule of the mapping, in the order XSLT would pick them.
  An empty template with a pattern is a rule that drops its records.
* An `xsl:choose` inside the Event (e.g. on an event id), each branch a rule, or a chain of `xsl:if`, each writing an Event.
* Named templates with their parameters, and imported helper XSLTs.
* JSON keys read by type (e.g. `string[@key='x']`).

A test that no field reads stays as an XPath condition.
An element written only under a test of more than its value being there (e.g. an `xsl:if` on `$user != '-'`) is listed as not read.
Anything else that no mapping can hold is listed too, and you choose whether to accept losing it, as for [hand edits]({{< relref "hand-edits#your-edit-uses-what-no-plan-can-hold" >}}).
Fields of the sample that the XSLT never reads are left out of the mapping read back.


## Describing it in Place

Describing a translation in place makes no new version of it.
The agent reads what it does, so that the build can make what comes after it (an index, or a forwarder), and its later builds can work from the mapping.

1. **Who runs the XSLT**: The agent finds every pipeline that runs the translation's XSLT, including those inheriting it from a template, with the feeds their filters read, each feed's streams and size, and an estimate of the survey.
   Where it serves several feeds, you choose which to survey.
1. **Reading it back**: The XSLT is read back into a mapping and a catalogue, as for a copy.
1. **Writing it down**: Without asking, the agent writes the mapping into the XSLT's description, after your own text, with a hidden link to the source notes, and the catalogue beside the pipeline.
   Without Edit on the XSLT or Create in its folder, it says what is lacking and who can grant it, and the catalogue stays in the build.

The pipeline itself, and its XSLT, are never changed, copied as a new version or promoted while the build describes them.
An in-place build promotes only the new documents it makes: the layout shows the pipeline it describes as _described in place, not promoted_, and promotion is refused where the build has made nothing new.
Drafting a new translation is refused too.


### Content Packs

A translation installed by Stroom's Content Store is overwritten, by UUID, each time the pack is pulled again on an upgrade, so anything written into it would be lost.
The agent writes nothing into such a pack: the mapping and catalogue it reads from the translation stay in the build.
Changes to the pack itself belong in the pack's source.

A pack imported as a zip leaves no mark on its documents, so the agent treats them as documents made by hand.
