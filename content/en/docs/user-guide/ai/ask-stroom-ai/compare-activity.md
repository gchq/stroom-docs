---
title: "Comparing a person's activity"
linkTitle: "Comparing a person's activity"
weight: 27
date: 2026-11-26
tags:
  - ai
  - search
description: >
  Comparing a person's activity in a period with their own usual activity, and optionally their peers', and screening everyone in a set of sources for unusual activity.
---

The agent can compare what a person did in a period with what they usually do, e.g. _"Has anything changed in alex.chen's activity this month?"_, _"Compare sam.patel's last two weeks with the six months before"_ or _"Is jo.smith downloading more than their team?"_.
It works only from counts Stroom and Elasticsearch work out over the indexes (events a day, active hours, distinct hosts and so on), never by reading the events themselves, so a year of activity is a few thousand numbers, and every figure is worked out in code.
It can also screen everyone in a set of sources, each against their own usual activity, and rank who to look at first.

{{< warning >}}
Each finding is an indicator, with its evidence and an alternative explanation, never a conclusion about the person.
Every result says so first, and the agent is told to say so too.
Who may compare a person's activity is decided by your administrator's [MCP Tool Policies]({{< relref "../agent-tools/tool-policies" >}}).
{{< /warning >}}

It is offered to a user who can use an {{< stroom-doc "ElasticIndex" >}} or a {{< stroom-doc "Index" >}}.
Each source is read as you, and audited as a search.

To see what a person did, hour by hour, see [Activity timelines]({{< relref "activity-timelines" >}}).


## Whose Activity

Name the person by their person id (the id processing decorates each event with, the same for all their accounts), or by one or more logon ids where the sources have no person field.
Each source is read by its person field, else by its user field, found as for a timeline: your question, the `## Fields` lines of the `AGENTS` documents that apply (`person:`, `user:`), else the field conventions (see [How Each Source is Read]({{< relref "activity-timelines#how-each-source-is-read" >}})).
Each source says which it was read by, and with which field.

A person id is never taken as a logon id unasked: where a source has a user field but no person field, the agent is told to ask again with the value as a logon id, if it is one.
Logon ids are matched exactly, unless you ask for their other written forms too (e.g. with or without the domain), which is slower.


### Other Accounts

Where a source is read by logon id, the person may act under other accounts too, such as an admin account `alex.chen_a` or an account in another domain.
As a comparison works from counts only, it looks for these accounts in the same way an [activity timeline]({{< relref "activity-timelines" >}}) does, but without reading any events:

* The accounts an `## Accounts` naming rule shapes from the person's own (e.g. `admin {user}_a`).
* The accounts a `linked:` line names.
* The accounts linked earlier in the chat, by your word or by what a timeline of the person found (an elevation naming both accounts, or the two used on the same host).

A name match alone is never taken as a link: a comparison doesn't look for accounts that merely contain the person's name, and leaves that to a timeline, which can confirm it by what the accounts did.
Each account is decided by the same rules, in the same order, as a timeline's (see the `## Accounts` section of [Standing Instructions]({{< relref "../pipeline-admin/configuration#standing-instructions-agents-documents" >}})), and the result names the line or evidence that linked or blocked it.
Where you give several logon ids, e.g. _"alex.chen and alex.chen\_a"_, one that an `## Accounts` line or the identity source links to the first is reported, and compared, as a linked account of the person's, not as one of their own.

Each linked account is compared against its own baseline, not mixed into the person's, and its findings are listed under the person with the account named, e.g. `Proxy (alex.chen_a)`.
Where the site has an identity source (an index tying each person id to the accounts they hold), named by an `## Accounts` `identity:` line, the person's accounts are read from it.
Where none is named, the agent looks for one only when you ask (e.g. _"find an identity source for these accounts"_): an index holding person ids and accounts is then offered to you, written as a line you can add, and never used unasked.
A link you confirm or reject in the chat is kept for the rest of the chat, never written into an `AGENTS` document: the agent offers a `not linked:` line for a link you reject, and a naming rule where several links you confirmed share a shape.


## The Periods

* **The window**: The period you are asking about, the last 30 days (including today) unless you say otherwise.
* **The baseline**: The person's usual activity, the 180 days before the window unless you say otherwise.
* **The unit**: Whether the window is compared a day, a week (the default) or a month at a time.

A date alone is a whole day in the person's time zone, and an end date is included, so _"June 1 to June 30"_ is all of June.
The baseline ends where the window starts, and the two together can be at most three years.


## The Sources

Name the sources to compare, or leave them to the agent:

* **A table attached to your question**: its query's data source is compared, read under the query's conditions, and its time range is the window unless you give one.
  Its column filters and conditional formatting aren't used.
  Where the table's source holds no documents in its time range, or it is a Lucene index (whose conditions can't be applied to the counts), the comparison is made with the usual sources and window, and the result says so.
* **A dashboard attached to your question** (and no table): the data sources of its tab.
* **Otherwise**: every Elastic and Lucene index you can use that holds documents from the baseline's start to the window's end.

An index holding none is left out, with why (_no documents in the period_ or _no shards_); one that can't be checked is still read, and the notes say so.
Where two Elastic Index documents read the same Elasticsearch indices (one's indices the same as or within the other's), only the wider is read, so the same activity isn't found twice.
A source with no time field, or with neither a person nor a user field for the person, is listed as left out, with why.

For each source, the agent compares:

* **Volume**: Events a day, active hours, and sums of numeric fields you name (e.g. _"bytes sent"_).
* **Rhythm**: The first and last activity of each day, and the hours of the week the person is active.
* **Breadth**: How many distinct hosts, applications and objects the person used each day (or other fields you name).
* **Novelty**: Values the person used for the first time.
* **Categories** and **location**, where the source has the fields (see below).

The time each source takes depends on its months: about three queries a month, plus a few more for each extra comparison, run in parallel.
The aggregates are kept in the chat's workspace, so asking again later runs only the days since.


## Checked before Scoring

Some changes have nothing to do with the person, so the agent checks for them before scoring:

* **Gaps in the data**: Days a source holds no data at all (e.g. past its retention) aren't scored.
* **Leave**: Days the person was away, from your question or the `AGENTS` documents, e.g. _"they were on leave 2026-08-03 to 2026-08-14"_, aren't scored.
* **Approved exceptions**: Days with a reason, e.g. _"2026-09-01 to 2026-09-05: approved data migration"_, aren't scored, and are listed with their reason.
* **Quiet runs**: Seven days or more with nothing are reported, not scored.
* **Source-wide shifts**: Everyone else's events a person a day, so that a change everyone shares (e.g. a new log source switched on) is put down to the source, and listed apart from the person's findings.
* **Feeds joining or leaving**: Where several feeds go into one index, each feed's first and last day is listed, and a change within a week of a feed joining or leaving isn't scored.
* **Fields starting or stopping**: A field held for only part of the period (e.g. a person id held only from a reprocessed range) is scored only over the days it is held.

Two further checks watch for things going quiet that should not, and are scored as features of their own:

* **Coverage**: For each source that usually reports the person (on half or more of their active days in the baseline, and at least 10 of them), the share of the days the person was active elsewhere on which it reports them too.
  A drop, while the source still holds data for others, is a finding (e.g. an endpoint agent no longer reporting from their machine); a day the source holds nothing for anyone is an outage, not scored.
* **Excluded patterns**: Each `## Exclusions` line of the `AGENTS` documents (at most 10) has its own days scored: its events, the objects it covers and its first and last times a day, so that activity hidden from timelines by an exclusion can't grow unseen.


## Findings

Each feature is scored in code against the person's own baseline:

* **Unusual windows**: A day, week or month far from the baseline's (a robust z-score of 3.5 or more, from the median), and a difference of at least half the usual level, or an hour for a time of day.
* **Change points**: The date a feature moved to a new level and stayed there.
* **Drifts**: A steady rise or fall over four months or more.
* **Rhythm**: A month whose hours of the week differ from the person's usual ones more than their months usually differ.
* **Values started and stopped**: Hosts, applications and so on first used in the window, and those used in the baseline but not since.

The answer gives at most 20 findings, ranked, each with its evidence and an alternative explanation, the findings put down to the source apart, a line a month, and the days most worth a closer look.
The agent can then build an [activity timeline]({{< relref "activity-timelines" >}}) for those days.

The files are written to the chat's workspace under `/outputs/compare/<person>/`: `daily-profile.csv` (the daily figures), `monthly-totals.csv`, `baseline-departures.csv` (every finding, with its workings), `feature-values.csv` (the values started and stopped), and with categories `<source>-activity-categories.csv`.
You can chart them, or ask the agent to.

Each finding's _workings_ are in its row of `baseline-departures.csv`: the baseline and how many days it held, its median and median absolute deviation, how the spread was estimated, the robust z-score against the threshold, and each check made before scoring with its outcome.


### How a Finding was Scored

Ask how a finding was scored, or why a person wasn't flagged for something, e.g. _"How was the out-of-hours finding worked out?"_ or _"Why wasn't alex.chen flagged for uploads on Tuesday?"_, and the agent explains one feature of the person's last comparison in the chat, step by step, with no new query:

1. The value in the window (or on the day you name).
1. Each baseline day's value, and why any day wasn't scored (leave, a gap in the data, an exception).
1. The median, the deviation and the spread.
1. The robust z-score against the threshold.
1. Each check made before scoring, and whether it held the finding back.
1. Whether it was flagged, and if not, why not.

Name the feature as the result shows it, e.g. _"Events in the category Job Search"_, and the source and day if there is more than one.
A feature that isn't scored a day at a time (the rhythm, the peers, a location) is explained by its finding's workings.
A feature the source doesn't have is refused, with the features it does have.
A comparison with findings tells the agent how to ask for this, naming a finding's feature, so a follow-up question doesn't need the comparison run again.


## Further Comparisons

### Peers

Only when you ask (e.g. _"compared with their team"_), the person is also compared with the others of their organisation in each source.
Each person's group is read from one of their events, from the `Organisation` element of the user's details (or `Unit`, `Group` or `Role`); a personal characteristic, such as nationality, is refused.

A finding is where the person's activity, as a multiple of their peers', moves from what it was in the baseline, or where their volume is at least twice their peers' median.
At most 200 people are read; past that, the agent asks whether to read the first 200 or leave peers out.
With fewer than five peers with events, the person isn't compared with them, and the agent says so.
Peers need the _Data - View_ permission.
The leaver and privileged user review [skill templates]({{< relref "skills#built-in-templates" >}}) compare with peers.


### Categories

Where a source has a category field (e.g. a web proxy's site category), each category's events a day are compared too, so a rise in, say, job search or personal cloud storage shows.
The field is found from your question, the `## Fields` line `category:`, or a field named like a category.
Your site's own list of values and their categories, and corrections, come before the field's.

Ask for categories on a source with no category field and the model classifies its values (into personal cloud storage, webmail, job search, anonymiser, archive or encryption tool, remote access, file sharing, social media, or other), in batches outside the conversation; these categories are marked as inferred.
Each value's category, and where it came from, is written to `<source>-activity-categories.csv`.


### Access

Name a field of the resources people reach (shares, repositories, sites), e.g. _"use the share name for access"_, and the agent finds groups of people who reach the same resources in the baseline.
The person reaching resources outside their group's, or resources no one in their group reached before, is a finding.


### Location

Where a source has a country field (or a location point, on an Elastic Index), the agent looks for countries new in the window, travel too fast to be possible between two places, and activity from abroad while on leave.


### What was Done to Them

Ask for what was done to the person as well (e.g. _"include changes made to their account"_), and the events whose target is the person are scored apart: a group or access granted, a password reset, MFA changed, failed logons against them, and accounts acting on them for the first time.
Only rises are findings, and leave is scored, as things done to an account while its owner is away are the point.
These findings are listed in a section of their own, never ranked with the person's own.


## Screening Everyone

Ask for everyone in a set of sources (e.g. _"Who in the proxy logs has the most unusual activity this half-year?"_), and the agent scores each person against their own baseline, with the same aggregates and scoring, and ranks them.
By default, it looks at the last year, the last six months being the window.

* **Ranking**: A person's score is the sum of their three largest findings, at most one a source and feature.
  A change shared by everyone else's data, or by a quarter of people over the same days, isn't ranked, nor is a lasting change from early in the baseline (e.g. a change of role).
* **Results**: The top 10 with their top three findings, how many others were scored, and `people-ranked.csv`, `baseline-departures.csv` (every finding, ranked or not) and `rare-values.csv` in the chat's workspace.
  The agent can then compare, or build a timeline of, one person, or [run a skill]({{< relref "skills#running-a-skill-for-several-people" >}}) for the people ranked.
* **Narrowing**: You can limit what is screened to some events, e.g. _"only the uploads"_.
* **Rare values**: Name a field (e.g. a destination domain), and the values held by very few people are reported, and those first held in the window are findings.
* **Peers**: Name a field that groups people, e.g. _"compare each person with their department, from the department field"_, and each person's group is the field's value on most of their events, compared with a sample of 50 of the group.
* **Periods**: Where the event types' roles say so (your request, the `## Event types` lines, else the event-logging schema), the time each person spends in a state such as `on_site` or `remote_session`, when it starts, and activity outside any period or remote while on site, are scored too.
  An event type no rule settles isn't counted, and the result says so.

A screen doesn't include what was done to people, access groups, other written forms of logon ids, or categories from a list or the model.
A screen needs data before the window: where a source has none, the agent says the first day it has, to start the baseline from.


### How a Screen Runs

Every person is screened in full.
On an Elastic Index, the counts are read by person, a page at a time, and each person is scored as their rows arrive, so a screen of thousands of people holds only a page in memory.

Before it starts, the agent counts the people in each source and estimates how many pages it will read and how long it will take.
Past 300 people, or an estimate past an hour, it asks you first: **Screen them all**, or **Narrow it first** (e.g. to some events or a shorter period).
Over MCP, a screen that large is refused with the estimate, unless the call says to run it anyway.
Your administrator can change these limits with `stroom.ai.workspace.screenAskPeople` and `stroom.ai.workspace.screenTimeLimit`.

While the screen runs, the chat shows how far it has got (e.g. _Screening Proxy Events: 1200 of about 4800 people scored, 9 page(s) read_), and the call stays open until it ends, up to the screen's time limit.
Stop it with the chat's **Stop** button, and the result says how far it got (e.g. _stopped after scoring 1200 of about 4800 people in Proxy Events_) and ranks no one, as a ranking of only some of the people would mislead.

The pages read are kept in the chat's workspace, so a screen asked again, or one that was stopped, carries on from them and reads only the days they don't hold.
Kept pages are capped at 1 GiB a chat (`stroom.ai.workspace.maxKeptPagesBytes`), the oldest dropped first, and don't count towards the chat's own workspace limit.


### Accounts in a Screen

In a source read by logon id, the screen also looks at accounts that are no one person's:

* **Service and machine accounts**: Accounts an `## Accounts` `never:` line names (a service's, shared, scanner or machine account) are left out of the people ranked, and the notes count them.
  Ask for accounts to leave out for this screen only (e.g. _"leave out anything starting svc\_"_), and the agent offers a `never:` line for them too.
  Ask for them to be screened (e.g. _"screen the service accounts too"_), and each is scored against its own baseline and ranked apart from the people, as `account <name>`.
* **Shared accounts**: An account with no host of its own, used on the same day from the hosts of several people, on two or more days.
  It is flagged, never linked to one person.
  An account that a person elevated to, and that others also ran as in the period, is treated as shared too.
* **Orphan privileged accounts**: An account of one of the `## Accounts` naming rules' shapes (e.g. `alex.chen_a`), whose owner isn't among the people active in the window and that no link names.
  The finding says whether the owner was seen in the baseline, and when the account was last used.

With an identity source, each person's accounts are grouped under them, each against its own baseline, and an orphan is only an account of a privileged shape that the identity source doesn't hold.
No one is taken to have left because they are missing from it.


### Staging Chains

A skill's `## Event chains` can name chains of events, e.g. a file read, then an archive created, then an upload, within an hour (see [Event Chains]({{< relref "skills#event-chains" >}})).
A screen run with the skill counts each person's completed chains a day as a feature of its own, scored against their own baseline, and a single day's completed chain is ranked on its own past the threshold.
A chain may span indexes, the events joined by the person id, else by the person a linked account is theirs.
A person whose events couldn't all be read (too many, or the time limit) has no chain feature, and the notes name them, so a chain is never undercounted without a word.


## Scoring Profiles

A [skill]({{< relref "skills#scoring" >}}) can say what is scored and how people are ranked when it runs, in a `## Scoring` section, e.g. a higher threshold, more weight on novelty, or the minutes outside the site's working hours as a feature of their own.
The skill's profile is applied when the comparison or screen names the skill, as the skill's own steps do.

The checks made before scoring always apply, whatever the profile: a line that would turn one off, or set the threshold below 2.5, is left out, and the result says so.
Every result, each finding's workings and each explanation name the profile and how it differs from the default.
What you ask for in the request itself comes before the profile, and the result says so.

Comparisons and screens are made by the `compare_activity` tool, which MCP clients can call too (see [Tool reference]({{< relref "../agent-tools/tool-reference" >}})).
