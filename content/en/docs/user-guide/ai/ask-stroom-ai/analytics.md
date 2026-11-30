---
title: "Analysing tables and charts"
linkTitle: "Analysing tables and charts"
weight: 23
date: 2026-10-27
tags:
  - ai
  - dashboard
  - search
description: >
  The analysis the agent can do on the rows of a dashboard or query table, the events behind them, and the charts drawn from them.
---

The agent can answer questions about the results you are looking at, e.g. _"Which users had the most failed logins this week?"_, _"What kinds of error message are there?"_ or _"What's this spike?"_.
It works out figures in code, with its tools, rather than by reading rows, so its counts and totals are exact.
It can then make what it found part of the dashboard: a column, a grouping, a highlight, a new table or a chart.


## What You Can Ask

Kind of analysis | For example | How the agent does it
-- | -- | --
Counting and ranking | _"Top 10 users by failed logins"_, _"How many distinct hosts are there?"_ | Groups the table's rows and counts, sums, averages or finds the smallest and largest, then sorts and limits.
Rates, ratios and percentages | _"What share of each host's requests failed?"_, _"Bytes per second for each transfer"_ | Works the value out for each row or each group, with an expression.
Time | _"Events per hour yesterday"_, _"Which weekday is busiest?"_ | Rounds times into buckets (minute, hour, day, week, month), or takes their parts (hour of day, weekday).
Filtering and comparing | _"Only the rows from node-2"_, _"Which users logged in from more than three countries?"_ | Filters rows by comparisons, text matches and regular expressions, before or after grouping.
Free text | _"What kinds of error message are there?"_ | Counts messages as patterns, with the varying parts masked, and summarises them.
The events behind the rows | _"Which of these logins used a proxy?"_, _"What usernames are in these JSON payloads?"_ | Fetches the events behind the rows, and takes values out of them by XPath or jq, as a new column.
Data beyond the table | _"How does that compare with last month?"_ | Runs a StroomQL query of its own into a further table.
A chart | _"What's this spike?"_, _"Is this rising?"_, _"Who links these groups?"_ | Reads the chart's render report: what it draws, what you have selected or zoomed in on, its trends and clusters.
Which charts fit | _"Which charts could I make from this table?"_ | Sorts the chart kinds into those the table can make now, those it could make after a change, and those that don't suit it.
Why a chart is empty | _"Why does this chart show nothing?"_ | Checks the chart's rows, its table's filters and grouping, and the selections filtering it.

Each answer says what it covers, e.g. the rows of the snapshot it was worked out from, or _"of the first 500 of 12,000 events"_.


## Attaching a Table

A table gets to the chat in one of these ways:

* A table's or a chart's {{< stroom-icon "ai.svg" "Ask Stroom AI" >}} _Ask Stroom AI_ button, which attaches the table's rows (for a chart, the rows it draws).
* Attaching a dashboard or query tab, after which the agent takes a snapshot of the results it shows when it needs them.
* The agent's own StroomQL queries, whose results it saves as tables.

An attached table is downloaded into the chat's workspace, up to 50,000 rows by default.
The model isn't given the rows themselves, but the table's profile: its row and column counts, and for each column its type, how many values are empty, roughly how many distinct values it has, its smallest and largest values and its most common values, with a few sample rows.
From that it decides what to ask of the data.


### Snapshots of a Tab

A snapshot of a dashboard's or query's results is taken once, and reused for later questions.
The agent tells you before it gives figures from a snapshot that is:

* **Stale**: The tab's query, expression, parameters or time range have changed since it was taken.
* **Incomplete**: The search hadn't finished, the table's row limit cut it short, or it holds fewer rows than asked for while more exist.

It then offers to run the search again, which can be slow, and does so only if you say yes, for that question.
If you say no, it answers from the old snapshot, saying which query it is from.
Ask about _"the first 100 rows"_ and only those are taken.


## How the Agent Works Out Figures

The agent is told to work out every figure (a sum, average, ratio, percentage, difference, rate, age, time bucket, or a value taken out of text) with a tool, never in its head, even from a few rows it can see.
Its table tool queries a table exactly, in Stroom's expression language, the language of dashboard column expressions:

Step | What it does
-- | --
Columns worked out for each row | e.g. `round(${bytes} / ${seconds}, 1)` for a rate, `formatDate(floorHour(${time}), 'yyyy-MM-dd HH:00')` for an hour bucket, `upperCase(substring(${host}, 0, 3))` for a site code.
Conditions | `=`, `!=`, `<`, `<=`, `>`, `>=`, contains (ignoring case), starts with, ends with, matches a regular expression, empty and not empty.
Grouping and aggregates | Count, count of distinct values, sum, minimum, maximum and average for each group, or an expression over each group, e.g. `round(sum(if(${status} = 'ERROR', 1, 0)) / count() * 100, 1)` for the percentage of errors.
Distinct values | Each distinct value, or combination of values, with how many rows have it.
Sorting and limiting | Largest or smallest first, and the top _n_.

Every function of the expression language is available, e.g. date functions, string functions, `if()`, `match()` and `decode()`.
Results can be written to CSV files in the chat's workspace, to work on further, to fetch the events behind, or to chart.
Times the table holds in UTC are shown to the agent in your time zone, with their offsets, while the file keeps them as written (see [Times and Time Zones]({{< relref "using-the-chat#times-and-time-zones" >}})).

Besides CSV and TSV, the table tool reads JSON Lines files (an object a line, e.g. a timeline's `events.jsonl`), each line a row of its values by their dotted paths.
It can instead make a row of each object of an array (e.g. each grant of each resource), carrying the line's own values (such as `StreamId` and `EventId`) and named fields of the objects holding it (e.g. the resource's name).
At most 200,000 rows are made, and a cut is said.

The table tool can also join another table first, and query the joined rows (e.g. _"Which mail items were read and then deleted by the same user?"_):

* Rows are joined where their key columns hold the same text, e.g. the user and the message id.
* A join can be limited to rows whose times are within some seconds of each other, or only those at or after this table's time.
* A join can instead match each row to the rows of another table whose interval (a start and an end) its time falls within, e.g. events during a person's periods on site, or, keeping only the rows nothing matches, the events in no such period.
  An interval with no end is open to the end of the data, and the join stays fast however many intervals there are.
* The other table's columns follow this table's, a column both tables have being named `right.<name>`.
* A join can instead keep only this table's rows that nothing matches, e.g. the logins with no logout.

For data the table doesn't hold, the agent can run a StroomQL query of its own (e.g. last month's figures, for a comparison), with `eval` to work values out, and query its results the same way.
If more than one data source could hold what you asked for, it asks you which, judging each by its documentation.
A field you name loosely (e.g. _"Recipient ID"_, or _"who received it"_) is looked up among the data source's fields by its words, ignoring case, separators and small misspellings, and then by the fields' descriptions; where several fields are as close, the agent asks you which you mean rather than guessing.
A query on an index whose answer through Stroom would mislead (e.g. `is null` on an Elasticsearch field, which matches every document) is refused, with what to query instead.

_"Show me"_, _"how many"_ and _"find"_ run a query and answer from it; _"create"_ or _"save a query"_ offer a Query document to run yourself.
If it isn't clear which you want, the agent asks.


### Totals and Rankings on Elasticsearch

For a total, top _n_ or grouped question on an {{< stroom-doc "ElasticIndex" >}} (e.g. _"Which users uploaded the most, by site domain?"_), the agent uses an ES|QL query, which Elasticsearch aggregates itself, rather than a StroomQL query, which reads every matching document into Stroom to group it.
StroomQL is still used for row-level results, for Lucene indexes and views, and for Stroom's own functions.

* **What the agent writes**: Only the commands after `FROM` (`WHERE`, `EVAL`, `STATS ... BY`, `SORT`, `LIMIT`, `KEEP`, `DROP`, `RENAME`, `DISSECT`, `GROK` and `MV_EXPAND`), as Stroom writes the `FROM` from the index document, so a query never names another index.
  Other commands, such as `ENRICH` and `LOOKUP JOIN`, are refused.
  A filter and a time range on the index's time field are added as for any search.
* **Worked out in the query**: Conversions (e.g. bytes to MB, with `EVAL`) and cut-offs (e.g. over 150 MB, with `WHERE` after `STATS`) are part of the query, not the agent's reply, so the rows are the answer.
* **Never a false ranking**: The rows are capped (at most 10,000, which is what the agent asks for unless it gives a limit of its own); rows cut short are said to be so, with a count of the groups or rows in all.
  As ES|QL can't page through results, a query cut at 10,000 rows is split by time window or narrowed instead.
* **Results**: The query, its first 100 rows and the counts are shown in the chat, and the rows are written to the workspace's `/outputs/esql/`, to work on further or to chart.
  Any warnings from Elasticsearch are passed on, e.g. that a condition met a multi-valued field and gave null, so the document was left out.
* **Only the fields Stroom lists**: A query reads only the fields the Elastic Index document lists, as a Stroom search does, so a field of a type Stroom doesn't support (e.g. `geo_point` or `flattened`) is refused as unknown, and a query with no `KEEP` of its own gives only those fields.
  Nested fields, and the fields inside them, are left out, as ES\|QL reads neither.
  A field the document lists that the index doesn't have is left out of the query, and named in the result.
  A condition on a dense vector field is refused, as ES\|QL can't search it: a StroomQL query or an index search makes the [semantic search](#dense-vector-fields-and-semantic-search) instead.
* **Refusals name the fix**: An unknown field gives the index's fields most like it, and a text field grouped by gives its keyword sub-field to group by instead.
  A column named with a reserved word (e.g. `first` or `by`) is to be renamed or quoted, and `IF()` is to be written as `CASE()`.
  A cluster older than Elasticsearch 8.14, or a Lucene index, is queried with StroomQL instead.
* **Stopping**: _Stop_ stops a query running in Elasticsearch, as well as the chat.
* **A busy cluster**: When Elasticsearch is short of memory or overloaded for the moment, the agent is told to try again shortly; when the query itself needs too much memory, it is told what to ask for less of (e.g. a narrower time range, or grouping by fewer fields).

{{< warning >}}
ES|QL counts and sums come straight from Elasticsearch, so they may include documents from streams you can't see or that have been deleted, which a Stroom search or dashboard leaves out.
They can differ from StroomQL's for that reason.
Use permission on the Elastic Index document is still checked, and each query is audited as a search.
{{< /warning >}}

The longest an ES|QL query may take is `stroom.elastic.search.esqlTimeout` (`PT2M`).
After a StroomQL aggregation on an Elastic Index that ES|QL could answer exactly, the agent is told the equivalent ES|QL and how many documents Stroom read, to use next time.


### Sequences of Events

For a question about events that happen in order (e.g. _"Did anyone plug in a USB device and then copy a file to it within 10 minutes?"_, _"20 failed logons then a success for the same user"_), the agent can hunt for the sequence across one or more data sources.
How the hunt is run depends on the data sources, and the result says which way ran and why:

* **Every step on an Elastic Index** (on one cluster): By default, Elasticsearch finds the sequences itself, with an EQL sequence query, rather than Stroom reading every event of each step.
  Where EQL can't run the hunt, Stroom runs it as a [streaming join](#the-streaming-join) instead.
* **Any step on another data source** (a Lucene index, a view, or any other Stroom data source): Stroom runs it as a [StroomQL windowed join](#on-other-data-sources), which finds two steps in order and nothing more.

The agent turns this on only when it needs it, and it is offered only to a user who can use a data source.
Everything below applies to Elastic Indexes; what a windowed join can do is under [On Other Data Sources](#on-other-data-sources).

* **Steps**: Each step names its index, its conditions (as for a search), and the fields that tie the steps together, e.g. the user and the host.
  A step can be one that must not happen (_"and then no logout"_), or happen a number of times in a row, and a sequence can be ended early by an event that cancels it.
* **Which entities count**: A step can instead say only which entities count, at any time, e.g. _"users in team A in the directory index"_, or, as a step that must not happen, those not in it.
* **Values written differently**: Where sources write a join value differently (e.g. `CORP\jsmith` in one and `jsmith` in another), a step's join field can be lower-cased, have its domain stripped, or be cut to a path's file name, so that they meet.
* **One person's sequences**: Name a person, by their person id or logon ids (e.g. _"did alex.chen copy files to USB and then email them out?"_), and every step is limited to their events, read by each index's person field, else its user field, as for an [activity timeline]({{< relref "activity-timelines#whose-activity" >}}).
  The result says how each index was limited.
  Logon ids are matched exactly, unless you ask for their other written forms too, which is slower.
* **Done to the person**: A step can be one done _to_ the person rather than by them, read by its index's target field, e.g. _"a privileged group granted to alex.chen, then a bulk download by them within a day"_.
  The person's own acts on themselves are left out of such a step.
* **The time window**: The steps must all happen within a window you give, at most 24 hours.
  If you don't say, the agent asks you, offering `stroom.ai.workspace.eqlDefaultMaxspan` (5 minutes) first: a wider window finds more sequences, but runs slower.
* **Before running**: Each step's events are counted first.
  A first step with more than a million events is too big for EQL, so it runs as a streaming join instead.
  Where a later step is far more selective, the agent is told to put it first if the order doesn't matter.
* **Results**: The query, the window, a summary for each entity (e.g. each user and host: its sequences, first and last, and the shortest gap) and the first 20 sequences are shown in the chat, and the sequences are written to the workspace (`/outputs/eql/` for EQL, `/outputs/sequences/` for a streaming join).
  The agent is also given a StroomQL query of the events behind the sequences, to offer you as a query or dashboard to review them, asking which index first where there are several.
* **Text fields**: A text field searched or joined on is read through a keyword sub-field of it, which the results name; a text field with none is refused.

EQL keeps up to 1,000 sequences by default, at most 10,000, the latest kept.
It doesn't find every overlapping sequence, so its results are _at least_ the sequences found, not an exact count.
Either way, the results come straight from Elasticsearch, with the same caveats as ES|QL counts.
_Stop_ stops the hunt in Elasticsearch too.
EQL sequences need Elasticsearch 7.10 or later, a step that must not happen 8.8, and a step repeated a number of times 8.7.

For a sequence of two steps with no step that must not happen, no repeated step and no cancelling event, the agent is also given the same sequence as a StroomQL windowed join, which it can offer you to save as a query.


#### On Other Data Sources

Where any step is on a data source other than an Elastic Index, such as a Lucene index or a view, the sequence is found with a StroomQL windowed join, run in Stroom as a query is.
It pairs each event of the first step with the events of the second step that share its join fields and follow it within the window, a row for each pair.

A windowed join is more limited than EQL or the streaming join:

* **Two steps only**: Three or more steps, a step that must not happen, a step repeated a number of times, and an event that cancels the sequence all need Elastic Indexes, and are refused before anything runs.
* **Conditions StroomQL can write exactly**: A case-insensitive match, a length, a regular expression, or a test for a field being empty or not are refused, as StroomQL has no exact form of them.
* **A condition on the second step**: The second step must have a condition of its own, as without one the join would read every event in every window.
* **A data source with a time field**: Each step's data source needs one.
* **The size of the first step**: The first step's events are counted first.
  If there are none, the join isn't run; past 100,000, or past 10,000 where there are more than 100 for each join value, it is refused, and the agent is told to narrow the first step, with the join it would have run.

The results are given as for EQL (a summary for each entity, and the pairs written to `/outputs/sequences/`), and the join itself is the query to offer you, to review the events behind them.
Where you need more than two steps, or a step that must not happen, the data must be in Elastic Indexes.


#### The Streaming Join

Where EQL can't run a hunt (a first step too big for it, indexes with different time fields, a step saying only which entities count, or a join value written differently), or when you ask for it, Stroom reads each step from Elasticsearch in the order of the values that join them, and merges the steps itself.
No step is cut short at Elasticsearch's limits of 10,000 results or buckets, and the count of sequences is exact.

* **An estimate first**: Each step's events and distinct join values are estimated before it runs.
  A join near its limits (`stroom.ai.workspace.joinMaxRows`, 10,000,000 events read, and `joinMaxKeys`, 1,000,000 join values) is asked about in a form, saying about how many events it will read, with how many workers, and how long it may take.
* **Time**: A join the estimate says won't finish within the query time limit is offered to run for longer, up to `stroom.ai.workspace.joinTimeLimit` (15 minutes), or within the usual limit.
  A join that reaches a limit stops, keeps what it found, and says why.
* **Workers**: The join is split by join value between workers (`stroom.ai.workspace.joinWorkers`, 4 by default), each putting its own search load on the cluster.
  The most selective step's values are, where there are few enough, used to narrow the other steps' searches.
* **Results**: Up to 10,000 sequences by default, at most 100,000, all of them counted.
* **When nothing is found**: The agent is told each step's own count and, for steps that share no join values, examples of each side's values (e.g. `CORP\jsmith` against `jsmith`) and the change that would make them meet.
  It never changes the indexes.
* **Gaps in the data**: Entities whose first step happened in the period and whose last never did are listed, to tell _"it didn't happen"_ from _"a source may be missing events"_.

A changed join value is worked out by Elasticsearch for every event, which takes about twice as long as a join without one; a field indexed already in one form joins at full speed.

To follow one user's activity over time across sources, rather than hunt for a sequence, see [Activity timelines]({{< relref "activity-timelines" >}}).


### Free Text

For free text, such as log messages, the agent can:

* Count the text as patterns, with numbers, IP addresses, dates and IDs masked, so that _"User 1234 logged in from 10.1.2.3"_ and _"User 5678 logged in from 10.4.5.6"_ count as one pattern.
* Summarise a column, which reduces it to its distinct patterns with their counts and, only if there are still too many, has the model summarise them in batches, looking for what you ask about, if anything (e.g. _"anything about certificates"_).


## Fields of Elastic Indexes

Two kinds of field in an Elastic Index need care, and the agent is told about them whenever it describes the index.


### Arrays of Objects and Multi-valued Fields

A field can hold several values in one document, e.g. an email's recipients, or a list of objects, e.g. each resource a user was granted with its own name and permissions.
The agent describes each array of objects with its fields, and says whether the index keeps each object's fields together:

* **A nested array** (mapped `nested`): Conditions joined by AND on its fields match within one object, as Stroom's search makes them one nested query.
* **An ordinary array of objects**: Elasticsearch flattens it, so conditions on two of its fields may match different objects (e.g. _"Bob was the bcc"_ may find an email where Bob was a recipient and someone else the bcc).
  The agent finds these from a sample of the index's documents, as the mapping can't tell them from a single object.

A search with conditions on two fields of one array of objects ends with a warning saying which of the two it is.
For an ordinary array, the index can't pair the fields, and the agent points to the events themselves: their Events XML keeps each object whole (see [The Events Behind the Rows](#the-events-behind-the-rows)).

Whole objects cost more to read, so they are read only when you ask: an [activity timeline]({{< relref "activity-timelines" >}}) can keep a whole array of objects for each event, for the table tool to make a row of each object.


### Dense Vector Fields and Semantic Search

An Elastic Index can have dense vector fields, each with an embedding model set in Stroom.
The agent describes each with its dimensions, similarity, embedding model and nearest-neighbour count.
A condition on one in a search (e.g. `content_vector = 'data exfiltration over email'`) isn't a filter but Stroom's semantic search: Stroom asks the embedding model for the text's embedding, and finds the documents nearest to it.

* **Order**: Stroom gives the hits in no order of similarity, and the result says so: an index search lists them newest first.
  Where the field has a rerank model, its query is sorted by the rerank score, highest first, and the result says so; a query that sorts its own rows keeps its sort.
* **Conditions**: Only an equals condition with text is a semantic search; any other condition on a vector field, a wildcard for the text, or a field with no embedding model, is refused before Stroom asks the model for an embedding.
* **Results**: A vector's numbers are never a column, and the result says what the semantic search found.

The activity tools and index surveys leave dense vector fields out.


## The Events Behind the Rows

When a table isn't grouped, each row carries the stream and event it came from (from the hidden `StreamId` and `EventId` columns), so the agent can look at the events themselves, e.g. for a value the table doesn't show.
For a grouped dashboard table, it takes the rows ungrouped, one per event, by running the table's search again separately.

1. It fetches the events behind the rows (up to 500 at a time by default, which needs the _Data - View_ permission), and reads one to find where the value is.
1. It searches them: with XPath for a value from each event, for text anywhere in each event (with a snippet around the match), or with jq for values inside JSON held in an event (e.g. every `username` at any depth of a message).
1. It adds what it finds as a column of the table, for the table tool to count, group or filter.

Answers from events say how many events they cover.
For an answer over all the data, the agent offers to add the value to the table itself with a [search extraction]({{< relref "search-extraction" >}}), or suggests a query on an indexed field.

The agent can also search an index directly, as a dashboard would, for an event you describe but can't point at, and trace a hit back to its raw record.
Each hit gives at most eight columns (its stream and event ids, the time, the fields searched, then those asked for); any asked-for column past them is named in the result, with how to get it (fewer fields, or a StroomQL query), never dropped silently.


## Keeping What You Found

Once the agent has found something, it can make it part of the dashboard or a query, proposed as a change for you to apply (_Apply to dashboard_), unsaved, for you to check and save:

* **Columns**: A column worked out with an expression (tried on the snapshot first), e.g. a domain taken from an email address, or a decoded status.
* **Grouping, sorting and filtering**: For example, group by the new column and sort by its count.
* **Highlighting**: A conditional formatting rule that colours, emboldens or hides rows, e.g. _"Highlight rows where the status is FAILED in red"_.
* **Tables by category**: A table for each category in the rows (e.g. a tab per event type), each with the columns that suit it and a filter.
* **Charts**: See [Creating charts]({{< relref "charts" >}}); a chart that needs a table change, such as a count per hour, is proposed with it, in one button.
* **A data preview**: A Text widget showing the event of the selected row (on a grouped table, its detail rows are turned on so that an event can be selected).
* **A query or a dashboard**: A new StroomQL Query document, or a change to the attached query, or a new classic or StroomQL dashboard (see [Building dashboards]({{< relref "dashboards" >}})).


## Analysing a Chart

Each chart Stroom AI generated sends Stroom a render report, which the agent reads: what it drew, any rows left out and why, and any error.
It also says what you are looking at:

* The part zoomed in on, e.g. a period of time
* What is selected, as the chart labels it
* The series hidden from the legend
* The interval an _Auto Interval_ chart groups by

So you can ask _"What's this spike?"_ or _"Explain what I've selected"_, and the agent reads the rows behind it from the chart's table.
The chart works out the figures below itself, and the agent quotes them from the report rather than reading them off the picture.


### Next Steps for a Chart

Ask what you can do with a chart (e.g. _"What can I do with this network graph?"_), and the agent offers two to four next steps that suit its kind and its data, naming the column, period or node, and recommending one, e.g. _"Find the groups among the 42 people messaging each other, and who links them"_.

Chart | Next steps the agent offers
-- | --
Network graph | Colour its [clusters](#clusters) and find the bridges between them; compare the clusters with a known grouping, such as departments; size nodes by their total links and show direction (who starts); narrow the dashboard to one person with a selection filter on their node.
Line chart, bars of dates, scatter plot | Draw a [trend](#trends); compare against a level with an average or threshold line; turn on _Auto Interval_ for detail as you zoom; read the rows behind a spike or dip.
Any chart | A better kind of chart for the data; filtering the dashboard by what is clicked (see [Filtering by a Chart]({{< relref "charts#filtering-by-a-chart" >}})).

A detail that isn't a column of the chart's table (e.g. each person's department, for a network's groups) can't be charted until it is one.
If it is in the events but not indexed, the agent offers to add it with a [search extraction]({{< relref "search-extraction" >}}), rather than inventing it.


### Trends

Line, bar (of dates) and scatter charts can draw a trend line: a straight-line fit, or a centred moving average (over about a tenth of the points, by default).
A trend needs an x it can follow (dates or numbers, not text, and bars in their own order, not sorted by value).
For each series (or the total, for a stacked chart), the report gives:

* The **direction**: Rising, falling or flat (flat meaning it changes by less than 5% of the series' average over the time shown).
* The **slope**, per a unit that suits the time shown, e.g. _+12/day_.
* **R²**, how well a straight line fits, from 0 to 1.
  Below about 0.3 the trend is weak, and drawn fainter; the agent then says the values vary too much to call it rising or falling.

With _Auto Interval_ on, the trend is of each interval's values, so it changes as zooming changes the interval, and the agent says which interval it was read at.


### Clusters

A network graph can colour its clusters: groups of nodes more linked to each other than to the rest, found with the Leiden method.
The links between clusters are greyed.
The report gives:

* How many clusters there are, and their **modularity**, how clear-cut they are (below about 0.3 they are weak, above about 0.5 clear).
* The largest clusters, each named after its most connected member (e.g. `mchen +11`), with its size.
* The **bridges**: The nodes linked to the most other clusters, often the people or hosts worth a closer look.

Mapping a known grouping, such as each person's department, to the graph's groups also gives the group most of each cluster is in.
A cluster mixing groups, or a group split across clusters, is often the finding.


### Which Charts a Table Can Make

Ask which charts suit a table, and the agent looks at the types of its columns (in a snapshot of the rows) and its grouping, and gives:

* The kinds it can make now, with the columns each would draw
* The kinds it could make after a change to the table, naming the change (e.g. a time rounded to the hour, formatted as Date Time and grouped, for a line chart)
* The kinds that don't suit it

A chart you describe in words is mapped to a kind, and the agent says which reading it chose, e.g. _"a calendar-like heatmap of activity"_ is either a calendar of counts by day, or a heatmap of weekday by hour of day.


### When a Chart Shows Nothing

Ask why, and the agent checks the render report, the rows of the chart's table, the table's filters and grouping, and the selection filters that feed it.
It says what is filtering the rows out, and offers the fix: often clearing a selection on another chart.


## Models without Tools

A model that can't call tools is given the first 10,000 rows of each table (by default), and told when there are more.
If they don't fit its context window, the tables are analysed in batches, and the partial answers are merged into one answer.
These limits, and the prompts used for batches and for merging, are set by an administrator on the **Table Analysis** tab of the chat's **Settings** (from the chat's {{< stroom-icon "ellipses-vertical.svg" "More" >}} _More_ menu).

Answers worked out this way are less exact than those of a model with tools, and the analysis above that relies on tools (expressions, the events behind rows, queries of its own) isn't available.

See [Creating charts]({{< relref "charts" >}}) for making and changing charts.
