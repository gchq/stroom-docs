---
title: "Volumes"
linkTitle: "Volumes"
weight: 170
date: 2021-07-27
tags:
  - volume
description: >
  Stroom's logical storage volumes for storing event and index data.
---

{{< todo >}}
Describe volumes
{{< /todo >}}


## Data Volumes

A data volume is where stream data is stored.
Data volumes are managed from the main menu:

{{< stroom-menu "Administration" "Data Volumes" >}}

A data volume's _Volume Type_ is either _Standard_, a directory on a file system, or one of the S3 types, which store the data in an S3-compatible object store.


### S3 Volumes

An S3 volume has:

* _AWS Identity_ - The AWS identity the volume calls S3 with: a stored _AWS Access Key_ credential, an AWS profile, Stroom's default AWS identity or no credentials, optionally assuming an IAM role.
  Only shown for S3 volumes.
  See [AWS Identities]({{< relref "docs/user-guide/security/aws-identities" >}}).
* _S3 Configuration_ - The S3 client settings as JSON: the region, bucket name and key patterns, endpoint and so on.

The volume is used by Stroom itself, not by a user, so whoever saves it needs _Use_ permission on its credential.

An S3 volume whose AWS identity the `stroom.aws` properties do not allow cannot be read or written, and Stroom logs an `ERROR` for it at startup.


## Index Volumes

An index volume is where the shards of Lucene indexes are written.
Every index volume belongs to a {{< glossary "Volume Group" >}}, and an index is set to use a volume group.
Index volumes are managed from the main menu:

{{< stroom-menu "Administration" "Index Volumes" >}}

An index volume has a _Type_:

* **Local** - A disk that only one node can see.
  The volume belongs to that node, and only that node can search or write to its shards.
* **Shared** - One mount that every node can see.
  The volume has no node, and any node can search or write to its shards.

See [Shared Index Volumes]({{< relref "docs/user-guide/indexing/shared-index-volumes" >}}).
