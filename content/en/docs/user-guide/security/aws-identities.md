---
title: "AWS Identities"
linkTitle: "AWS Identities"
weight: 22
date: 2026-12-07
tags:
  - aws
  - s3
  - security
description: >
  Choosing the AWS identity that Amazon Athena Data Connections, S3 Config documents and S3 volumes call AWS with, and how administrators control it.
---

Three parts of Stroom call AWS:

* [Amazon Athena Data Connections]({{< relref "docs/user-guide/search/data-sources/data-connections/athena" >}}), to run queries.
* S3 Config documents, which the {{< pipe-elm "S3Appender" >}} pipeline element writes to S3 with.
* S3 volumes, which store stream data in S3.

Each chooses the AWS identity it calls AWS with in the same way, using the _AWS Identity_ settings described here.


## Choosing an Identity

_AWS Identity_
: Where the identity comes from:

  * **Stored credential** - An _AWS Access Key_ [credential]({{< relref "credentials" >}}) from the Credentials store.
    This is the usual choice, as the key is held encrypted and only users with _Use_ permission on the credential can use it.
  * **AWS profile** - A named profile from the AWS config and credentials files of the Stroom nodes, e.g. `~/.aws/config`.
    Only profiles an administrator has allowed may be used.
  * **Stroom's default AWS identity** - Whatever the AWS SDK's default credentials chain finds on the node: environment variables, system properties, web identity, the default profile, or the container or instance role.
    It can only be used if an administrator has allowed it.
  * **No credentials (public bucket)** - Unsigned requests, for reading a public S3 bucket.
    Not offered for Athena.
  * **Credentials in the S3 client settings below** - S3 Config documents and S3 volumes only.
    The older `credentials` and `assumeRole` in the document's S3 client settings JSON are used, see [Older S3 Settings](#older-s3-settings).

_Credential_
: For a stored credential, the _AWS Access Key_ credential to use.

_AWS Profile_
: For a profile, its name.

_Role ARN (optional)_
: An IAM role to assume with the identity, e.g. `arn:aws:iam::123456789012:role/StroomAthenaReadOnly`.
  Leave it empty to use the identity itself.
  Only roles matching a pattern an administrator has allowed may be assumed.

_External ID (optional)_
: The external ID the role's trust policy requires, if any.
  Usually only needed for a role in another AWS account.

The screen checks the identity as you change it and shows a warning if the `aws` properties do not allow it.
The settings can still be saved, so an administrator can allow them afterwards, but every AWS call is refused until they are allowed.

Choose an identity, or a role, that can only do what Stroom needs: read the tables an Athena Data Connection queries, or read and write the one bucket an S3 volume uses.


## Who Uses the Credential

A stored credential is looked up when a query, task or stream first calls AWS, and is kept until it ends, so a changed or deleted key, or a changed _Use_ permission, applies from the next query, task or stream.

* **Athena** - The user running the query needs _Use_ permission on the credential, as well as on the Data Connection.
* **S3 Config documents** - The {{< pipe-elm "S3Appender" >}} runs as the pipeline's run-as user, who needs _Use_ permission on the credential.
* **S3 volumes** - Volumes are used by Stroom itself, not by a user.

Whoever saves a Data Connection, S3 Config document or S3 volume also needs _Use_ permission on its credential when they change the credential, role, External ID, or the settings beside them (the Athena settings, or the S3 client settings).
These decide where the key, and the work of everyone who uses it, is sent.
Saving other changes, such as a volume's status or a document's description, needs no _Use_ permission.

When a role is assumed, the role session is named after the subject ID of the user running an Athena query, e.g. `stroom-user-jbloggs`, so AWS CloudTrail shows who ran it.
Pipeline and volume work names the session after the Stroom node, e.g. `stroom-node-node1a`.
The prefixes keep a user and a node with the same name apart.
Users cannot choose the session name.

Each Athena query assumes its role afresh, so a busy Data Connection makes many STS calls.
Keep this in mind for STS quotas and CloudTrail volume.


## Administration

An administrator decides which profiles and roles Athena Data Connections and S3 Config documents may use, and whether they may use Stroom's own identity, with these properties under `stroom.aws`.
See [Properties]({{< relref "docs/user-guide/properties" >}}).

S3 volumes are not limited by these properties, as only a user with the _Manage Volumes_ permission can change one: a volume may use Stroom's own identity, any profile on the nodes, and any role.
A volume's profile name is typed rather than chosen from a list, and must be defined on every node that reads or writes the volume.
The [rules for S3 settings](#older-s3-settings) still apply to volumes.

| Property | Default | Purpose |
|----------|---------|---------|
| `allowDefaultCredentials` | `false` | Whether Stroom's default AWS identity may be used, chosen directly or reached through S3 client settings that hold no key of their own. |
| `allowedProfiles` | None | The names of the AWS profiles that may be used, matched exactly, e.g. `athena-readonly`. With none, no profile may be used. |
| `allowedRoleArns` | None | Regular expressions that the ARN of a role must match one of before it may be assumed, e.g. `^arn:aws:iam::123456789012:role/Stroom.*$`. With none, no role may be assumed. |

Everything is off by default.
Profiles and Stroom's own identity belong to the Stroom server, so without these controls any user who can create a document could reach whatever they can.

A profile must be defined on every Stroom node that may make the AWS call.

{{% warning %}}
S3 Config documents whose settings hold no credentials have always used Stroom's default AWS identity.
They now stop working until `aws.allowDefaultCredentials` is set to `true`, so set it before upgrading if you rely on it, or give them a stored credential or profile.
Likewise, add any role their settings assume to `aws.allowedRoleArns`, and any profile they name to `aws.allowedProfiles`.
{{% /warning %}}

At startup Stroom checks every S3 Config document against these properties and the [rules for S3 settings](#older-s3-settings), and every S3 volume that is not closed against the rules for S3 settings.
It logs an `ERROR` for each one that would be refused, naming it and the problem, and the property to set where one would allow it.
The check changes nothing and does not stop Stroom starting.


### What the Properties Do Not Limit

Keep these in mind when deciding what to allow:

* **They apply to everyone.**
  Stroom's own identity, an allowed profile and an allowed role can be used by every user who can create a Data Connection or S3 Config document.
  S3 volumes can use Stroom's own identity, for example an EC2 instance role or an EKS service account role, without `allowDefaultCredentials`; turn it on only if documents need it too, as pipeline authors could then write anywhere that identity can, including the volumes' buckets.
* **Users choose the External ID.**
  If roles for several teams trust the same identity with different External IDs, a user who knows another team's External ID can assume that team's role, if `allowedRoleArns` allows it.
  Make `allowedRoleArns` match only the roles Stroom users should have, rather than a broad pattern.
* **Credentials are named, not fixed.**
  A document or volume refers to its credential by name.
  If a credential is deleted or renamed, a user who can create credentials can create a new one with the old name, and documents and volumes naming it then use the new key.
  Limit who can create credentials, and check documents and volumes that named a credential before reusing its name.
* **The check tells users what is allowed.**
  Any user can ask Stroom whether an identity is allowed, so the allowed profile names are not secret, and the role patterns can be found by trying role ARNs.
  When a role cannot be assumed, users see the role and the AWS error code; AWS's own message, which can name Stroom's own role, is only logged.


### Example: a Read-Only Role from a Profile

A profile can itself assume a role, using a key held only on the Stroom nodes.
For example, in `~/.aws/config` on every node:

```ini
[profile stroom-base]
region = eu-west-2

[profile athena-readonly]
role_arn = arn:aws:iam::123456789012:role/StroomAthenaReadOnly
source_profile = stroom-base
```

With the key of `stroom-base` in `~/.aws/credentials`, allow the profile:

```yaml
appConfig:
  aws:
    allowedProfiles:
    - "athena-readonly"
```

An Athena Data Connection can then choose _AWS profile_ `athena-readonly`, and only reach what that role can.
The role in a profile is set by whoever writes the node's AWS files, so `allowedRoleArns` does not apply to it.


## Older S3 Settings

The S3 client settings JSON of S3 Config documents and S3 volumes can still hold `credentials` and `assumeRole`, as before.
They are used when _AWS Identity_ is _Credentials in the S3 client settings below_, and they follow the same rules.
For an S3 Config document, a `default` credential, or none at all, is Stroom's default identity, a `profile` credential must name an allowed profile, and a role in `assumeRole` must be allowed in `aws.allowedRoleArns`.
An `assumeRole` must have a `request` with a `roleArn`.

These settings cannot be used alongside a chosen _AWS Identity_, and the document is refused if it has both.

To protect the server's own identity, S3 client settings may not:

* name a file on the Stroom server, in `profileFilePath` or `webIdentityTokenFile`;
* set `endpointOverride`, or `httpConfiguration.trustAllCertificatesEnabled`, when requests are signed with Stroom's own identity or a profile, as a signed request sent to another host, or read on the way, could be replayed to AWS;
* set `assumeRole.clientConfig.endpointOverride` when the STS client uses Stroom's own identity;
* set `assumeRole.request.roleSessionName`, the web identity `roleSessionName`, or the request's `tags`, `transitiveTagKeys`, `sourceIdentity` or `providedContexts`, as IAM policies can grant access on them.

A stored credential can be used with any endpoint, e.g. for an S3-compatible service.


### Moving a Key into the Credentials Store

A secret key held in the S3 client settings can be read by anyone who can read the document, so the screen warns about it.
To move it:

1. Create an _AWS Access Key_ credential holding the access key ID and secret access key, see [Credentials]({{< relref "credentials" >}}).
1. Give _Use_ permission on it to the users who need it: the run-as users of pipelines using an S3 Config document, or the administrators who manage S3 volumes.
1. In the document, choose _AWS Identity_ _Stored credential_ and the new credential.
   If the settings assumed a role, enter it in _Role ARN_ (and _External ID_), and for an S3 Config document allow it in `aws.allowedRoleArns`.
1. Remove `credentials` and `assumeRole` from the S3 client settings JSON, and save.
