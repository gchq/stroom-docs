---
title: "Vector Search"
linkTitle: "Vector Search"
weight: 55
date: 2026-12-16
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
With a [similarity threshold](#similarity-threshold), the nearest documents that are not similar enough are dropped too.

### Long text in a Lucene field

A Lucene index holds one vector for a field in each document.
Text longer than the field's _Segment Size_ is split into segments, each segment is embedded, and the document stores the average of their vectors.
The vector then stands for the text as a whole, so a long text that is mostly about one thing and briefly about another is less likely to be found for the brief part.
For the same reason, a NOT or `!=` keeps a long text that has one passage similar to the search text, if the rest of it is not.


## Conditions

A vector field offers three conditions:

* `=` - Finds the documents nearest to the text.
  e.g. `Content = "failed login from abroad"`.
* `!=` - Removes the documents similar to the text.
  It needs a [similarity threshold](#similarity-threshold), and is described under [Excluding similar documents](#excluding-similar-documents).
  e.g. `Content != "scheduled backup completed"`.
* `in dictionary` - Finds the documents nearest to each line of a {{< stroom-doc "Dictionary" >}}, and returns the documents found for any line.
  Each line is one text; blank and repeated lines are left out.
  e.g. `Content in dictionary "Suspicious Phrases"`.

`Content = *` finds the documents that have a vector, as on other fields, and `not Content = *` finds those that do not.
This is not a vector search, so the rules below do not apply to it, and it gives no text for [reranking](#reranking).

Other conditions, including `in`, are refused, as described [below](#what-is-refused).


## Similarity threshold

A similarity threshold says how similar a document must be to the text to count as similar.
It is optional, and blank by default, which leaves vector searches as they were.

* On a Lucene index it is set on each vector field, as the field's _Similarity Threshold_.
* On an Elasticsearch index it is set once for the index, as the index's _Vector similarity threshold_, as the index has one embedding model.

The threshold is a score from 0 to 1, where higher means more similar.
It is the same score on both kinds of index, worked out from the field's similarity function:

| Similarity function | Score |
|---|---|
| Cosine, or dot product | (1 + similarity) / 2, so 0.5 means unrelated and 1 means the same direction |
| Euclidean distance (`l2_norm`) | 1 / (1 + distance²) |

So for cosine, a threshold of 0.8 means a cosine similarity of 0.6.
On an Elasticsearch index this is not the raw value that the `similarity` option of a `knn` query takes, so a value copied from an Elasticsearch query needs converting.

A good value depends on the embedding model and the data, so try a few searches and look at the scores before choosing one.

A threshold has two effects:

* `=` and `in dictionary` still find the _k_ nearest documents, and then drop those scoring below the threshold.
  So a search for a text that nothing resembles can return nothing, instead of the _k_ least unlike documents.
* It allows `!=`, and vector terms inside a NOT, as described [below](#excluding-similar-documents).

The score is worked out from the vectors at full precision, so a document scoring exactly the threshold counts as similar on both kinds of index.

### Fields a threshold cannot be used with

Maximum inner product gives scores above 1, so it has no 0 to 1 score to compare with a threshold:

* A Lucene field with a threshold cannot be set to use maximum inner product; the field editor refuses it.
* If a Lucene field's similarity function is changed after it was indexed, each index shard keeps scoring with the function it was indexed with.
  A search that uses the threshold on shards indexed with maximum inner product is refused, with a message to rebuild the index.
* On an Elasticsearch index, the threshold is not used on a `max_inner_product` field, or on a field of `byte` or `bit` vectors.
  Nor is it used on a field that the indices matched by the index name map with different similarity functions or element types, for example when an index pattern matches indices made before and after the mapping changed.
  `=` and `in dictionary` on that field still find the nearest documents, without the cut, and the search shows a warning.
  `!=` and NOT on that field are refused.

On an Elasticsearch index the score is worked out by a Painless script in the query, so the cluster must allow inline scripts (`script.allowed_types` must include `inline`, as it does by default).


## Excluding similar documents

With a [similarity threshold](#similarity-threshold) set, a vector term inside a NOT, or with `!=`, removes the documents that score at or above the threshold against its text.
It keeps every other document, including those with no vector.

```stroomql
from "My Index"
where Feed = "AUTH-EVENTS"
  and Content != "scheduled backup completed"
select Content
```

This returns the documents in the feed `AUTH-EVENTS` that are not similar to the text.
`not Content = "scheduled backup completed"` does the same, and `not Content in dictionary "Routine Messages"` removes the documents similar to any line of the dictionary.

This is not a nearest-neighbour search.
Stroom checks the similarity of each document that the rest of the query keeps, so it is exact, but it costs more the more documents it checks.

On a Lucene index, one search may make at most 10 million similarity checks on each node, counting each document once for each text it is checked against.
A search that makes more is stopped with a message to narrow it, for example with a shorter time range or fewer texts.
The limit is the property `stroom.search.shard.maxVectorSimilarityChecks`.
On an Elasticsearch index the checks run on the cluster, under the cluster's own limits on search time and memory.

* **Something else must narrow the search.**
  The negated term must be ANDed with a condition that is not a vector term and limits the documents, such as a feed, user or event type.
  A dashboard or query time range counts, if the index has a time field.
  A condition that matches every document does not count, such as `!=`, a NOT, `= *` or `.*`.
  Without one, the search is refused, as every document in the index would be checked.
* **It can sit beside a vector search.**
  In `Feed = "AUTH-EVENTS" and Content = "failed login" and not Content = "test account"`, the _k_ nearest documents to "failed login" are found among the documents in the feed that are not similar to "test account".
  The negated term does not count towards the rule against two vector terms in one AND.
* **Nested vectors.**
  On an Elasticsearch index, a document whose vectors are in a nested object is removed if any of them is similar.
* **Two negations cancel.**
  `not Content != "phishing"` is the same as `Content = "phishing"`: it finds the nearest documents, and needs no threshold.

`Content = "x"` and `not Content = "x"` do not split the documents in two.
The first finds at most _k_ documents scoring at or above the threshold, while the second keeps every document scoring below it, so documents that are similar but not among the nearest are in neither.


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
The search shows a warning when this happens.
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

* **A vector term inside a NOT, or with `!=`, without a similarity threshold**, other than `*`.
  A vector search finds the nearest documents; it cannot find everything except them.
  Set a [similarity threshold](#similarity-threshold) to [exclude similar documents](#excluding-similar-documents).
* **A negated vector term that nothing else narrows**, as every document would be checked.
  AND it with another condition, such as a feed, or set a time range.
* **A threshold that cannot be used**, such as one outside 0 to 1 saved by an import, or a negated term on a field it cannot be used with (see [above](#fields-a-threshold-cannot-be-used-with)).
* **Two vector terms in the same AND**, including in an AND nested inside it.
  Each finds its own nearest documents, so they rarely share any.
  Join them with OR, or put both texts in one term.
  An AND of two ORs that each hold a vector term, such as `(Content = "a" or Feed = "X") and (Content = "b" or Feed = "Y")`, is refused too.
* **`in`**.
  Use `in dictionary`, or OR several `=` terms.
* **A dictionary or query with too many texts.**
  Each text is embedded and becomes a separate search, so a query can hold at most 32 vector texts in all.

A saved query that uses any of these needs changing before it will run.


## Reranking

When the table includes a vector field's rerank score column, Stroom asks the field's rerank model to score each result against the query's text.
Only the texts that find documents are used: the texts of `!=` terms and of terms inside a NOT are not.
With more than one vector text on the field, from several terms or from the lines of a dictionary, each result is scored against every text and keeps its highest score.
Results that score below the rerank score minimum for every text get no score.
On an Elasticsearch index those results are left out.

Each text costs one call to the rerank model for every batch of results, so a field with more than 10 texts is not reranked.
The score column is left empty and a warning says why; the search still runs.
