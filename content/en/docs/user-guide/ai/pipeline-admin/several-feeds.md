---
title: "Builds of several feeds"
linkTitle: "Several feeds"
weight: 13
date: 2026-11-26
tags:
  - ai
  - feed
  - pipeline
description: >
  One translation for several feeds of the same source: surveying and comparing the feeds, indexing them, and promoting one pipeline that reads them all.
---

The same source often arrives on several feeds, e.g. one feed for each site running the same product.
A build can cover them all with one translation, rather than a build for each.
This is a kind of [onboarding]({{< relref "onboarding" >}}), so everything on that page applies as well.
Name the feeds when you ask, e.g. _"Onboard the ACME firewall logs from the ACME-SYD and ACME-LON feeds"_.


## Surveying Every Feed

Each feed is [surveyed]({{< relref "onboarding#surveying-an-existing-feed" >}}) in turn, as feeds can differ, and the build's status names the next feed still to survey.
The kinds of event aren't [classified]({{< relref "onboarding#classifying-the-kinds-of-event" >}}) until every feed has been surveyed.

Every feed is also checked for a translation already reading it, which the agent can [start the build from]({{< relref "existing-translations" >}}).


## Comparing the Feeds

Once every feed is surveyed, the agent compares them and shows you:

* **How they differ**: Formats, fields and kinds of event that only some feeds have, and the time zones their times are in.
* **Each feed's volume**: Its streams, size and first and last dates, and whether it is dormant (no stream for 30 days).
* **Conflicting standing instructions**: Rules in the feeds' folders' `AGENTS` documents that the tools apply (`## Fields`, `## Required imports`, `## Component templates` and `## Documentation`) and that differ from one feed to another (see [Standing instructions]({{< relref "configuration#standing-instructions-agents-documents" >}})).

You confirm in a form that one translation is to cover them all, and choose which rule to follow for each conflict.
The agent then applies your choices to the build's imports, documentation layout, fields and component templates.
After promotion, it offers to write the lines you chose into the `AGENTS` document of the folder the feeds share, so later builds follow them.

Where a feed's times carry no zone, a second form asks each feed's time zone, or one zone for all of them.
Each record's time is then read in its own feed's zone, from the stream's `Feed` meta attribute.

Your answers are kept with the build, and hold while the feeds' surveys are unchanged.


## Indexing

Before the index is made, the agent compares who may read each feed:

* **Where readers differ**, it proposes one index for each feed.
  Sharing one index needs you to choose it, as everyone who can use the index then sees every feed's events.
* **Where readers match**, it asks you whether to have one index or one for each feed.

With one index for each feed, each feed has an indexing pipeline of its own, writing only its own feed's Events into an index named for that feed.
The build's status lists the feeds still without an index.

Where several pipelines feed one index, its plan is the union of their fields, and a field they index with different types is refused, naming the field and both pipelines.
The index's documentation says where a field's source differs from one pipeline to another.


## Checking Coverage

The checks say how far they reached each feed:

* Checking the Events, and verifying the index, give the streams and records of each feed, and name any feed with none.
* The pipeline's documentation says which feeds' streams were stepped, and which of the build's feeds weren't.
* The build's status gives each feed's streams, size, first and last stream, and whether it is dormant.


## Promotion

Promotion makes one processor filter for each pipeline, covering every feed of the build (each a `Feed is` term under an `OR`), created disabled as always.
A feed that an enabled filter of the same pipeline already selects is left out, and a feed with no feed document is warned of.
The review states each feed's streams, size and first and last dates before you approve.

Where the feeds are in different folders, the agent asks where the build's shared documents go: the first feed's folder, or another you choose.

Where old filters already select some of the build's feeds (e.g. an earlier version's translation of one feed), the result gives each new filter a switch-over to follow, in order, with a link for each step:

1. Change the old filter's selection, or the dictionary it selects through (naming the dictionary's other users), so that it no longer selects the feeds this build moves.
1. Let the old filter's open tasks finish.
1. Enable the new filter.

The agent edits no old filter or dictionary itself.
Its next steps never advise disabling a filter, pipeline or XSLT that still serves feeds outside the build, nor the old indexing filters that follow it.

After promotion, the build's status reports the feeds' selection: any feed selected by two versions' filters, or by no enabled filter, and old filters with tasks still open.
