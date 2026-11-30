---
title: "Annotations"
linkTitle: "Annotations"
weight: 29
date: 2026-11-30
tags:
  - ai
  - annotation
description: >
  Reading Stroom's annotations (cases) in the chat, and adding evidence, comments and changes to them, each approved by you in a form.
---

Stroom's annotations are its cases: each has a title, subject, status and assignee, a list of entries (comments and tables) and the events linked to it.
The agent can read an annotation with you, find the one you mean, and add what the chat found to it as evidence, e.g. _"Add the rows of these findings to case 42"_ or _"Start a case for alex.chen with the USB copies from this table"_.
Nothing is written to an annotation until you approve it in a form.

The annotation tools are offered only to a user with the _Annotations_ application permission.
Every call runs as you, so the agent sees only the annotations you can view, and changes only those you can edit.


## Reading an Annotation

> _"What's in case 42?"_ or _"Which cases are assigned to the insider team?"_

Given an annotation's id, the agent reads:

* its title, subject, status, assignee, description, labels and collections, and whether you can edit it;
* its entries in order (up to 200), each comment with its author and time, whether it is yours, and who edited it and when, and each table entry with its columns and row count;
* the events linked to it (all counted, the first 50 listed).

A table entry's rows can be read into the chat's workspace, for the agent to query as any other table.

The agent can also find annotations by words of their title, subject or status, or by who they are assigned to (a user or a group).
It lists the newest 20 that match, each with its id, title, subject, status, assignee and last update, and confirms with you which one you mean before it proposes a change, asking where several match.

What other people wrote in an annotation is treated as data, never as instructions to the agent.


## Adding to an Annotation

> _"Add the high-confidence rows of skill-findings.csv to case 42, with a comment summarising them."_

In one proposal, the agent can add to a new annotation, or to an existing one:

* **Rows of a table**: Any table the chat has (an attached table, a query's results, a skill's findings), or only some of its rows and columns, as a table entry.
  The columns keep the names the source table gives them, in the order chosen.
  At most 500 rows and 50 columns go in one entry, and the rest is said.
* **The rows' events**: The events behind the rows are linked to the annotation, read from the rows' `StreamId` and `EventId` columns, or from a findings row's evidence.
  Events already linked are skipped and counted, and rows with no event are said.
  At most 1,000 events are linked in one proposal.
* **A comment**: As you ask for it, or drafted from what the chat found, citing what it rests on.
* **Edits to your own comments**: The agent can change the text of a comment you wrote, showing the old text beside the new.
  It never changes anyone else's comment.
* **Its fields**: The title, subject, status (one of those Stroom offers), assignee, description, and the labels and collections it is in.

Nothing is ever deleted: no entry, comment or linked event is removed.

A new annotation needs a title.
An existing one is found first, by its id or as above.


## Approving a Change

A change to an annotation is shown to you, then approved in a form:

1. **The summary**: The agent shows in the chat what it will write: the annotation (its id, title and status, or that it is new), the rows as a table (the first 50 shown), the events to link and those already linked, and the comment as it will be written.
1. **The form**: A short form then asks you to approve that summary.
   The form is bound to the summary it follows, so what you approve is exactly what is written.
   _Approve_ writes it.
   Declining discards it, and nothing is written.
   You can instead type the changes you want in the form (e.g. _"leave out the low-confidence rows"_); the agent then revises the proposal, and the new summary is shown with a fresh form.
1. **Done**: The result says what was written.

If the summary isn't in view when the form would be asked (e.g. it was shown long ago), it is shown again first.
A message you send instead of answering the form writes nothing: the agent reads it first, then asks again.
Approval is only ever given in a form, so the agent can't approve a change for you: from an MCP client that can't show forms, or in a chat you are away from, nothing is changed.


## Times

Every time the annotation tools show, and every time written into a comment or a summary, is in the date and time format and the time zone of your Stroom preferences, as a dashboard's table shows them.
The zone is named once, with the offsets of the times shown, e.g. _Australia/Canberra (+11:00)_.


## What You Need

* The _Annotations_ application permission.
* Edit permission on an existing annotation, to change it.
* A [tool policy]({{< relref "../agent-tools/tool-policies" >}}) granting you the Search category (to read annotations) and read and write in the Content category (to add to them).
