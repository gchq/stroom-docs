---
title: "MCP Tool Reference"
linkTitle: "MCP Tool Reference"
weight: 25
date: 2026-10-27
tags:
  - ai
  - mcp
description: >
  The tools Stroom's MCP endpoint offers, by tool policy category, and the resources it serves with them.
---

Stroom's MCP endpoint (`/mcp`) offers the tools below, as do the [Ask Stroom AI]({{< relref "../ask-stroom-ai" >}}) chat.
A user is offered only the tools of the categories their [MCP Tool Policies]({{< relref "tool-policies" >}}) grant them, and each call runs as them, with their permissions.
A client asks Stroom for the full description and arguments of each tool when it connects.


## What the Changes Column Means

Value | Meaning
-- | --
No | The tool only reads (or works things out), and is offered under a read-only policy.
Yes | A call changes something in Stroom. The user is asked to approve it first, in a form shown by the client.
Yes, confirms | A call changes something in Stroom. The tool asks the user in a form of its own, saying what it will do and letting them correct it, so it isn't approved a second time.
Build only | A call can only change the documents in its onboarding build's folder, so the user isn't asked: nothing outside the build changes until `promote_build`, which asks.
Workspace | A call only changes files in the session's workspace. Over MCP, the user is still asked to approve it first, in a form shown by the client.

A tool marked _some calls_ has calls that only read (e.g. a dry run), which a read-only policy allows; only its calls that change something need read and write.
A call that changes something needs a client that can show forms (MCP elicitation), and is refused otherwise (see [Agent Tools]({{< relref "_index.md#how-the-tools-are-governed" >}})).


## Core

Documents, folders, the date and time, questions for the user, and the session's workspace files.

Tool | What it does | Changes
-- | -- | --
`ask_user` | Asks the user questions in a form and waits for the answers. | No
`describe_feed` | What a feed holds and, given a field, what the field means and how to search it. | No
`document_documentation` | Reads a document's Documentation tab. | No
`document_info` | A document's type, path, tags, history, version and dependencies. | No
`document_links` | Follows dependency links (dependants or dependencies) from documents. | No
`find_in_content` | Finds text in documents' content, such as XSLTs, text converters and dictionaries. | No
`find_reference_data` | The reference data maps the environment loads, for {{< xslt-func-link "lookup" >}} in a translation, and the pipelines and feeds that load them. | No
`folder_contents` | An Explorer folder's documents, streams, processor filters and task counts; finds documents by name. | No
`get_current_date` | Today's date in the user's time zone. | No
`get_current_datetime` | The current date and time in the user's time zone, and in UTC. | No
`get_current_time` | The current time of day in UTC. | No
`get_instructions` | The AGENTS documents that apply to folders or documents. | No
`check_instructions` | Checks the AGENTS documents that apply in a folder, or a draft of one, for what the tools can't apply as written and what would work better, each with its fix (see [Checking Standing Instructions]({{< relref "../pipeline-admin/configuration#checking-standing-instructions" >}})). | No
`find_skills` | Searches the [skills]({{< relref "../ask-stroom-ai/skills" >}}) the user can read, or reads one by name, checked first; with values for its parameters, asks for any required one missing in a form. | No
`run_skill` | Runs a saved [skill]({{< relref "../ask-stroom-ai/skills" >}}) for each person in a list or a table's column, by its explicit calls alone (at most 25 people) or with its judgement steps applied by the model to each person's results alone (at most 10); only calls that cannot change anything, each checked as a direct call is; the cost asked first; each person's findings gathered into one table, with a summary row each. | No
`check_skill` | Checks a saved skill, every skill of a `SKILLS` document, or a draft: its structure and parameters, its example calls against the tools and the user's tool policies, its data sources and fields, and its Event chains against recent events; with suggestions, each with its fix. | No
`get_utc_time_offset` | A time zone's offset from UTC. | No
`read_document` | A document's content, or what a processor filter selects; a pipeline as Stroom runs it, merged with its templates; an element of the newest event-logging schema Stroom holds. | No
`delete_file` | Deletes a file in the workspace's `/outputs/`. | Workspace
`grep` | Finds lines of a workspace file, or of every file in a directory, that match some text. | No
`jq` | Runs a jq query on a workspace JSON file, on each value in it or, with `slurp`, once on all of them as one array. | No
`ls` | Lists the workspace's files. | No
`pipeline` | Chains the data tools over workspace files. | No
`read_file` | Reads lines of a workspace file. | No
`str_replace` | Replaces text in a workspace file. | Workspace
`summarise_column` | Reduces a free-text column to patterns, and summarises them. | No
`table` | Queries a workspace table (CSV, TSV, or JSON Lines, optionally a row for each object of an array) with Stroom expressions, optionally joining another table first: by key, within some seconds, or to the intervals its times fall within; times in UTC are shown in the call's time zone. | No
`wc` | Counts a workspace file's lines and bytes. | No
`write_file` | Writes a file in the workspace's `/outputs/`. | Workspace
`xpath` | Runs XPath on a workspace XML file. | No


## Search

StroomQL queries, data sources, the events behind search results, and annotations.

Tool | What it does | Changes
-- | -- | --
`describe_data_source` | A data source's fields, conditions and documentation, and the searches of an index that would mislead; an Elastic Index's arrays of objects with their fields, and its dense vector fields with their embedding model; or one field, named loosely in the user's words. | No
`activity_timeline` | Builds one user's or person's [activity timeline]({{< relref "../ask-stroom-ai/activity-timelines" >}}) over a period from Elastic Indexes: what they did on each host or in each source, what they were working on, when they were idle, and the events missing from the sources; optionally, apart, what was done to them. | No
`compare_activity` | Compares one person's activity in a period with their own past (and, if asked, their peers'), from the indexes' totals only: volume, hours, breadth and new values, optionally categories, what they reach and location; gives at most 20 ranked findings, each an indicator with its evidence and another explanation, never a conclusion about the person. | No
`esql_query` | Totals, top _n_ and grouped answers on an Elastic Index, aggregated by Elasticsearch with ES\|QL, reading only the fields Stroom lists for the index, and naming any it lists that the index lacks. | No
`sequence_query` | Finds ordered sequences of events by the same user or host within a time (e.g. a device plugged in, then a file copied to it): with EQL in Elasticsearch, or, where EQL can't (too many events, or steps EQL can't take), by joining the indexes' events in Stroom; on other data sources, a windowed join of two steps; optionally only one person's, and with a step for what was done to them; the chat offers it only to a user who can use a data source. | No
`fetch_events` | Fetches the events behind rows of StreamId and EventId, or a stream's records, into an XML file. | No
`list_data_sources` | Lists the data sources the user can query, leaving out Elastic and Lucene indexes that hold no data, each named with why. | No
`run_stroomql` | Runs a StroomQL query into a workspace table, refusing one on an index whose answer would mislead; a condition on a dense vector field is a semantic search, its hits ordered by rerank score where the field has a rerank model; warns of a search naming two fields of one array of objects. | No
`search_events` | XPath, text or jq search over fetched events, into a table; or, given an index, finds events in it as a dashboard would (at most 8 columns a hit, naming any asked-for columns left out), a semantic search on a dense vector field included. | No
`validate_stroomql` | Checks a StroomQL query without running it. | No
`read_annotation` | Reads an [annotation]({{< relref "../ask-stroom-ai/annotations" >}}) the user can view (its fields, entries and linked events, and a table entry's rows into the workspace), or finds annotations by words of their title, subject or status, or by assignee. | No


## Content

Creating and changing Stroom documents: feeds, pipelines, translations, text converters, dictionaries, documentation and onboarding builds; and adding to annotations.

Tool | What it does | Changes
-- | -- | --
`start_onboarding` | Starts onboarding a source as events, a discovery index or reference data, or an assessment of an aggregated feed: makes its build and profiles the samples to tell their format and fields. | Build only
`start_build` | Creates (or finds) a build's workspace folder, for events, a discovery index, reference data or an assessment, optionally from feeds already holding data, asking first before carrying on from a build with steps done. | Build only
`build_status` | Where an onboarding build stands: its next step, what is left before promotion, each step's state, and any fields processing reported as read by no rule. | No
`promote_build` | Moves a finished build's documents to their final folders, once the user has seen where everything goes and approved it, then tidies up its test feeds, test indexes and their dashboards unless the user unticks it; makes one processor filter per pipeline for all the build's feeds, with the steps to switch over from old filters, and asks which streams a new version's filter reads. | Yes, confirms
`create_feed` | Creates a feed in the build folder, under a name the user confirms, including a source type group's own output feed. | Yes, confirms
`find_pipeline_templates` | The pipeline templates a new pipeline can inherit from, best first, with what a child of each must supply. | No
`describe_template` | How the environment uses a pipeline template, before making a child of it. | No
`create_pipeline` | Creates a pipeline as a child of a template, setting only what the child supplies; a new version of a source's pipeline; or a source type group's pipeline. | Yes, confirms
`copy_pipeline` | Copies a promoted pipeline into the build as its new version (named as the original with a newer version), with exactly the original's structure and settings, under names the user confirms; says the template it inherits from. | Yes, confirms
`update_pipeline` | Changes a pipeline the build created: element properties, and the reference data its XSLT looks up. | Build only
`draft_translation_mapping` | Drafts a field mapping from the sample, for a translation into event-logging XML. | No
`build_translation_xslt` | Writes the translation XSLT from a field mapping, rather than by hand, including a source type group's XSLT and the feed's shared modules. | Build only (some calls)
`build_data_splitter` | Writes a Data Splitter from a description of a text format, runs it on the sample, and checks it with Stroom's own parser. | Build only (some calls)
`build_reference_xslt` | Writes the XSLT of a reference data pipeline, or of a context loader, from a mapping. | No
`propose_context_lookup` | On the user's request, works out how records are enriched from their stream parts' context data (the key, its match rate and a preview), then gives the pieces that build it. | Yes, confirms
`rebuild_mapping` | Rebuilds the field mapping kept with a translation XSLT, from the XSLT itself. | Yes, confirms
`check_xslt` | Checks an XSLT before it is saved or stepped; given the XSLT it is to replace, what that XSLT already calls outside Stroom is a warning, not an error. | No
`check_events` | Checks event XML against the event-logging schema held in Stroom, and against quality rules beyond the schema. | No
`save_xslt` | Saves an XSLT written by hand, or an indexing XSLT from its plan, in the build. | Build only
`save_text_converter` | Saves a text converter in the build. | Build only
`save_dictionary` | Saves a Dictionary in the build. | Build only
`compare_feeds` | For a build of several feeds: how their surveys differ (formats, fields and kinds of event only some have, time zones), each feed's volume and dates, and the AGENTS rules that conflict across their folders, for the user to confirm and choose. | Build only
`record_source_notes` | Keeps the user's vendor or event documentation, notes condensed from it, and the agent's own knowledge of a source (marked as such, with a confidence), as {{< stroom-doc "Documentation" >}} documents in the build. | Build only
`catalogue_event_types` | Catalogues the source's event types before the translation is drafted: what each means and how its records are recognised, each proposal checked against every sampled record and confirmed by the user a set at a time, with its timeline role; where a pipeline already translates the source, offers to start from it, as a copy or described in place. | Build only
`write_documentation` | Creates or updates the {{< stroom-doc "Documentation" >}} document for a pipeline in the build, or for an existing index. | Build only
`draft_cef_mapping` | Drafts a mapping of the source's Events to CEF (ArcSight Common Event Format) output. | Build only (some calls)
`review_coverage` | Whole-feed coverage of an events pipeline: the kinds of event the sample missed, from the records its translation couldn't match, kept as Unknown, or sent to a catch-all rule; on an aggregated feed, adds source types not seen before to the build's registry. | Build only
`propose_annotation` | Adds evidence to an [annotation]({{< relref "../ask-stroom-ai/annotations" >}}), new or existing: a table's rows (or some of them) with their events linked, a comment, edits to the user's own comments, and changes to its fields, shown in the chat and approved in a form; never deletes. | Yes, confirms
`list_visualisations` | The charting libraries installed, the kinds of chart each draws, and the Visualisations in Stroom. | No
`xslt_lookups` | The reference data lookups XSLTs make, and which loaders write each map. | No


## Indexing

Indexes, their fields, and Elasticsearch index templates.

Tool | What it does | Changes
-- | -- | --
`get_field_conventions` | The field naming conventions for indexes (e.g. ECS), and the user's choice of backend and naming, recorded with the build. | No
`find_elastic_clusters` | The Elastic Cluster documents with their connection URLs (never credentials), and the Elastic Index documents that use each. | No
`draft_index_mapping` | Drafts the build's index: its fields, from the Events, following a field convention. | Yes, confirms
`propose_index_template` | Builds the Elasticsearch index template for the indexing pipeline's destination index, for the cluster admin to apply. | Yes, confirms
`check_index_template` | Checks a user's Elasticsearch index template, and its component templates, against the indexing pipeline. | Yes, confirms
`create_index_doc` | Creates the build's index document. | Yes, confirms
`create_indexing_pipeline` | Creates the build's indexing pipeline from a template, or, with no discovery template in Stroom, a discovery pipeline of its own. | Build only
`rename_index` | Uses another Elasticsearch index name wherever the build uses one. | Yes, confirms
`verify_index` | Verifies indexed events through Stroom (a workspace dashboard on the index, then test searches), rather than by querying the backend. | Yes, confirms
`elastic_index_templates` | Reads the index template and component templates that apply to an Elastic Index document's index, from its cluster. | No

The tools never write to Elasticsearch: an index template is given to the user (or their cluster admin) to apply.


## Processing

Streams, processor filters and tasks, sampling and stepping.

Tool | What it does | Changes
-- | -- | --
`stream_meta` | Finds streams and their meta, grouped and aggregated if asked. | No
`summarise_streams` | Summarises streams' errors (grouped and triaged) or events (counts per event type and action). | No
`locate_event` | Traces a stream, or one event in it, back to the raw stream, record, pipeline and code it came from. | No
`processing_status` | A pipeline's processor filters and their progress, and its processor tasks by status. | No
`processor_tasks` | Processing failures and why, backlogs, and task lists and counts across the cluster. | No
`explain_processing` | Why processing isn't happening (or is slow) for a pipeline, feed, stream or the whole cluster, checked link by link from the nodes and jobs to each processor filter, with a fix for each finding. | No
`explain_retention` | How long data is kept, and when and why it is deleted, from the data retention rules. | No
`measure_records` | Measures the longest record in whole raw streams, and the Data Splitter buffer size that holds it. | No
`profile_sample` | Profiles raw data, to tell its format (or formats), fields, time stamps, and lines that continue a record or make up one event (nothing is saved). | No
`survey_feed` | Samples a feed's streams over its lifetime and groups their records into kinds of event, asking the user how much further to read a part it has read only partly; finds an aggregated feed's source type field, and a source type the user names. | Build only (some calls)
`record_source_types` | Profiles an aggregated feed's source types and writes its registry, with the build's scope and source type group, as the user chooses. | Yes, confirms
`set_shape_handling` | Shows a table of kinds of event, then records in the build that they are left untranslated on purpose (or no longer are). | Yes, confirms
`upload_sample` | Sends sample data to a feed, as the source's data is received, with its context data if given; for files on the user's machine, gives commands to post them. | Build only
`step_pipeline` | Steps one record through a pipeline and shows what each element does to it. | No
`step_sample` | Steps every record of the sample streams and gives one verdict for the whole sample. | No
`step_records` | Steps chosen records of existing streams, where they are. | No
`compare_outputs` | Steps the same records through the current pipeline and a candidate, and compares each record's output field by field. | No
`summarise_fix` | Proves a fix by stepping the streams with it, and packages it for the user with the code's diff. | No
`evaluate_pipeline` | Gathers the facts for an evaluation of a pipeline, the same sections every time for its kind: its errors, a stepping verdict, and the checks for an events, indexing, CEF or reference data pipeline. | No
`create_processor_filter` | Creates a processor filter, for Stroom to process streams through a pipeline, first checking that a build's Elasticsearch index doesn't already hold documents, and that the survey of a build's existing feed is complete. | Yes, confirms
`set_processor_filter_enabled` | Disables a processor filter on a pipeline the build created (the user enables filters themselves). | Build only
`reprocess_streams` | Processes streams again through a pipeline under development, after a change. | Yes, confirms
`wait_for_processing` | Waits until each input stream's processing has ended, then reports the output and Error streams it wrote. | No


## Administration

Configuration, volumes and the cluster's work.

Tool | What it does | Changes
-- | -- | --
`config_properties` | Searches, gets and lists system properties, with where each value comes from; secrets masked. | No
`server_tasks` | The tasks running on every node now, as _Monitoring_ > _Server Tasks_ shows them. | No
`volumes` | The data and index volumes, how full they are, and what Stroom does when they fill. | No


## Tools Only in the Chat

These tools work on the chat itself, or offer buttons in it, so the MCP endpoint doesn't offer them:

* `current_results`: Snapshots the results of the attached query or dashboard.
* `memory`, `task_list`, `read_turn` and `search_history`: The chat's memory (only read in _Ask_ and _Plan_ modes), task list and history.
* `propose_query`, `propose_query_change`, `propose_dashboard`, `propose_dashboard_change`, `propose_documentation_change`, `propose_code_change` and `propose_visualisation`: proposals the user applies with the chat's buttons.
* `preview_extraction` and `propose_extraction_pipeline`: Try a search extraction on the events of the attached dashboard's table, and offer a button to create it.
* `instruction_evidence` and `propose_instructions`: Gather the choices the user has made again and again in their own chats, and propose them as a folder's standing instructions (its `AGENTS` document), for the user to review and apply (see [Suggesting standing instructions]({{< relref "../pipeline-admin/configuration#suggesting-standing-instructions" >}})); `propose_instructions` can also draft a folder's `## Fields` lines.
* `propose_skill`: Drafts a [skill]({{< relref "../ask-stroom-ai/skills" >}}) from the chat or a description, starts one from a built-in template, trial-runs a draft, and proposes saving, changing, removing or undoing a skill as a diff, for the user to review and apply.
* `gantt_chart`: Draws a workspace table of times as a timeline in the chat.
* `propose_timeline_dashboard`: Offers a button that writes a timeline the chat built as a Data Connection with a timeline chart, then opens the New Dashboard dialog for a dashboard of it (see [Activity timelines]({{< relref "../ask-stroom-ai/activity-timelines" >}})).


## Resources

With its tools, the endpoint serves MCP resources the tools refer to:

* **Guides** (`stroom://guide/<name>`, listed at `stroom://guides`): how to work with Stroom's content, e.g. `xslt`, `event-logging`, `data-splitter`, `json-input`, `reference-data`, `indexing`, `cef`, `documentation` and `visualisation`.
* **Field convention profiles** (`stroom://conventions/<name>`): the field naming conventions for indexes, `ecs` and `stroom-flat`.

When a client connects, Stroom also sends it instructions on how its tools work together, such as the order of an onboarding build.
