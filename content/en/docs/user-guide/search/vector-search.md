---
title: "Vector Search"
linkTitle: "Vector Search"
weight: 55
date: 2026-12-10
tags:
  - search
  - query
description: >
  Searching a dense vector field for the documents closest in meaning to some text, and how vector terms combine with other conditions.
---

{{% warning %}}
Dense vector search is experimental.
{{% /warning %}}


## What a vector term does

A dense vector field holds an embedding of some text in each document, made by an AI embedding model when the data is indexed.
A search term on that field, such as `Content = "failed login from abroad"`, does not match words.
Stroom embeds the term's text with the same model and finds the documents whose vectors are nearest to it.

A vector term finds the _k_ nearest documents, not every document that is similar.
For a Lucene index, _k_ is the field's _Nearest Neighbour Count_ (10 by default), and it applies to each index shard, so a search returns up to _k_ documents for each shard.


## Conditions

A vector field offers two conditions:

* `=` - Finds the documents nearest to the text.
  e.g. `Content = "failed login from abroad"`.
* `in dictionary` - Finds the documents nearest to each line of a {{< stroom-doc "Dictionary" >}}, and returns the documents found for any line.
  Each line is one text; blank and repeated lines are left out.
  e.g. `Content in dictionary "Suspicious Phrases"`.

`Content = *` finds the documents that have a vector, as on other fields, and `not Content = *` finds those that do not.
This is not a vector search, so the rules below do not apply to it, and it gives no text for [reranking](#reranking).

Other conditions, including `!=` and `in`, are refused, as described [below](#what-is-refused).


## Combining vector terms with other conditions

### AND

The conditions ANDed with a vector term narrow the documents it searches.
For example:

```stroomql
from "My Index"
where Content = "failed login from abroad"
  and Feed = "AUTH-EVENTS"
select Content, Feed
```

This finds the _k_ documents in the feed `AUTH-EVENTS` that are nearest to the text.
It does not find the _k_ nearest documents in the whole index and then keep the ones in that feed, which could leave few or none.
NOT conditions ANDed with the term narrow the search in the same way, e.g. `and not Feed = "TEST-EVENTS"`.

The conditions narrow a vector term inside an OR or a nested AND too.
In `Feed = "A" and (Status = "open" or (Content = "phishing" and Type = "email"))`, the vector term searches the documents with feed `A` and type `email`.

{{% note %}}
On an Elasticsearch index, a vector field inside a nested object is not narrowed this way.
The term finds the _k_ nearest documents in the whole index, and the other conditions then keep only those that meet them, which can leave few or none.
{{% /note %}}

### OR

Vector terms can be ORed, with each other or with other terms.
Each vector term finds its own nearest documents, and the search returns the documents that any term finds.

```stroomql
from "My Index"
where Content = "failed login from abroad"
   or Content = "password reset by help desk"
select Content
```


## What is refused

Some queries have no sensible meaning for a search that finds the nearest documents.
Stroom refuses them before the search starts and shows a message, rather than returning misleading results.

* **A vector term inside a NOT, or with `!=`**, other than `*`.
  A vector search finds the nearest documents; it cannot find everything except them.
  The NOT would return nearly the whole index.
* **Two vector terms in the same AND**, including in an AND nested inside it.
  Each finds its own nearest documents, so they rarely share any.
  Join them with OR, or put both texts in one term.
  An AND of two ORs that each hold a vector term, such as `(Content = "a" or Feed = "X") and (Content = "b" or Feed = "Y")`, is refused too.
* **`in`**.
  Use `in dictionary`, or OR several `=` terms.
* **A dictionary or query with too many texts.**
  Each text becomes a separate search, so a query can hold a limited number of vector texts in all.
  For a Lucene index the limit is the search property `maxBooleanClauseCount` (1,024 by default); for an Elasticsearch index it is 1,024.

A saved query that uses any of these needs changing before it will run.


## Reranking

When the table includes a vector field's rerank score column, Stroom asks the field's rerank model to score each result against the query's text.
With more than one vector text on the field, from several terms or from the lines of a dictionary, each result is scored against every text and keeps its highest score.
Results that score below the rerank score minimum for every text get no score.
On an Elasticsearch index those results are left out.

Each text costs one call to the rerank model for every batch of results, so a field with more than 10 texts is not reranked.
The score column is left empty and a warning says why; the search still runs.
