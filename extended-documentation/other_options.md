# Options Reference

The three required input options are `aws-region`, `credential-source`, and
`output-method`. Also, almost all runs of the action will include a
`role-to-assume`. (If you run the action with a `aws-access-key-id` and
`aws-secret-access-key` but no `role-to-assume`, the action will simply verify
that the access key is valid; no new credentials will be returned).

Here are some other ways the action can be configured.

## Role Session Names

A
[role session name](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html#condition-keys-sts)
can be specified using the `role-session-name` input. Role session names can
make auditing your logs easier. If no input is provided, a default role session
name of `GitHubActions` will be used.

*Note: you might find it helpful to set the `role-session-name` to
`${{ github.run_id }}` so as to clarify in audit logs which AWS actions were
performed by which workflow run.*

## Session Tagging

When using the action with any Credential Sources other than OIDC or Web
Identity Token Files,
[session tagging](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_session-tags.html)
will be used by default. (OIDC and Web Identity Token Files call
AssumeRoleWithWebIdentity, which doesn't support passing tags as parameters;
this is a limitation of the STS Service. Session tagging requires a claim format
which neither GitHub OIDC nor EKS Web Identity Token Files support).

The session will be tagged with the following tags:

| Key             | Value                   | Type      |
| --------------- | ----------------------- | --------- |
| GitHub          | "Actions"               | Default   |
| Repository      | GITHUB_REPOSITORY       | Default   |
| Workflow        | GITHUB_WORKFLOW         | Default   |
| Action          | GITHUB_ACTION           | Default   |
| Actor           | GITHUB_ACTOR            | Default   |
| Commit          | GITHUB_SHA              | Default   |
| Branch          | GITHUB_REF              | Default   |
| EventName       | GITHUB_EVENT_NAME       | Droppable |
| BaseRef         | GITHUB_BASE_REF         | Droppable |
| HeadRef         | GITHUB_HEAD_REF         | Droppable |
| RunId           | GITHUB_RUN_ID           | Droppable |
| Job             | GITHUB_JOB              | Droppable |
| TriggeringActor | GITHUB_TRIGGERING_ACTOR | Droppable |

(Refer to [GitHub's documentation for `GITHUB_` environment variable
definitions][gh-env-vars])

Tags whose source environment variable is unset are omitted (e.g., `BaseRef` and
`HeadRef` are only set on `pull_request` events).

[gh-env-vars]:
  https://docs.github.com/en/actions/reference/workflows-and-actions/variables#default-environment-variables

**Default tags** are always emitted when session tags are used.

**Droppable tags** are automatically added to the set of default session tags.
If the session tags exceed the [packed size limit][packed-size-limit], these
tags will be dropped, and the AssumeRole call will be retried. If it still
fails, the action will error out. (It is difficult to predict the packed size
before making the call, as session tags and session policies are compressed into
a binary format as part of the call.)

[packed-size-limit]:
  https://docs.aws.amazon.com/IAM/latest/UserGuide/id_session-tags.html#id_session-tags_know

TODO: DESIGN FOR DROPPING TAGS ONE AT A TIME IN SMART ORDER

### Disable tagging

You can disable tagging by setting `role-skip-session-tagging` to true.

### Session Tag Chaining

To [forward session tags to subsequent sessions in a role
chain][session-tag-chaining], you can use the `transitive-tag-keys` input to
specify the keys of the tags to be passed.

[session-tag-chaining]:
  https://docs.aws.amazon.com/IAM/latest/UserGuide/id_session-tags.html#id_session-tags_role-chaining

*Note that all subsequent roles in the chain must have
`role-skip-session-tagging` set to `true`*
TODO CHANGE THIS DESIGN (since we're redesigning tag dropping)
<!-- CHANGE THIS. This is b/c our tags were all or nothing. We can just
rewrite the logic so that we still pass the non-transitive tags (and just don't
pass the ones that they want to stay transitive )

POSSIBLE FIX: maybe have another input for droppable session tags?
see`Tags.member.N` in
https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html -->

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
with:
  transitive-tag-keys: |
    Repository
    Workflow
    Action
    Actor
```

### Custom session tags

You can add custom session tags using the `custom-tags` input, which accepts a
JSON object. Custom tags cannot override existing tags. Note that AWS allows a
maximum of 50 tags (so you can supply a maximum of 43 custom tags), although it
is likely that you will exceed the [packed size limit][packed-size-limit]
before you exceed the maximum number of tags.

*Note: all tag values must conform to
[the tag requirements][sts-tag-requirements].
Values longer than 256 characters will be truncated, and characters outside the
allowed set will be replaced with an underscore (`_`).*

[sts-tag-requirements]:
  https://docs.aws.amazon.com/STS/latest/APIReference/API_Tag.html

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
with:
  custom-tags: '{"Environment": "Production", "Team": "Platform"}'
  ...
```

## Using an HTTP Proxy

If you need to use an HTTP proxy you can set it in the action manually with the
`http-proxy` input.

<details>
<summary>Proxy configuration</summary>

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
with:
  aws-region: us-east-2
  role-to-assume: my-github-actions-role
  http-proxy: "http://companydomain.com:3128"
  credential-source: ...
  output-method: ...
```

</details>

### No Proxy

When you are using an HTTP Proxy, you can specify a list of hosts to bypass the
proxy with the `no-proxy` input. This input takes a comma-separated list of
hosts/domains/IPs.
<!-- TODO: fix it so that we support hosts/lowercasing? -->

## Session Policies

IAM
[Session Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html#policies_session)
allow you to limit the permission scope of the assumed role. You can use them in
this action to scope down permissions without having to make changes to the IAM
role.

### Inline session policies

You can write an inline policy to use as a session policy for the assumed role
with the `inline-session-policy` input.

<details>
<summary>Inline session policy examples</summary>

The inline session policy must be provided as stringified JSON. You can write it
on a single line:

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
with:
  inline-session-policy: '{"Version":"2012-10-17","Statement":[{"Sid":"Stmt1","Effect":"Allow","Action":"s3:List*","Resource":"*"}]}'
```

Or you can provide it as nicely formatted JSON as well:

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
  inline-session-policy: >-
    {
     "Version": "2012-10-17",
     "Statement": [
      {
       "Sid":"Stmt1",
       "Effect":"Allow",
       "Action":"s3:List*",
       "Resource":"*"
      }
     ]
    }
  ...
```

</details>

### Managed session policies

You can also provide the ARN(s) of IAM Managed Policies that you want to use as
session policies. The policies must exist in the same account as the role.

<details>
<summary>Managed session policy examples</summary>

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
with:
  managed-session-policies: arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

And we can pass multiple managed policies likes this:

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
with:
  managed-session-policies: |
    arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
    arn:aws:iam::aws:policy/AmazonS3OutpostsReadOnlyAccess
```

</details>

## Custom STS endpoint

Use the `sts-endpoint` input to override the AWS STS endpoint URL. Use this to
point to an STS-compatible API (eg. MinIO, LocalStack). Most users should not
set this option and instead let the SDK derive the correct endpoint from the
specified region.

## Role Duration

The default duration when assuming a role is 1 hour. You can change this by
setting the `role-duration-seconds` input. Acceptable values range from 15
minutes (900 seconds) to 12 hours (43200 seconds).

## Retries

By default, this action retries a failing STS call up to 12 times (with
exponential backoff). If you'd like, you can set the number of retries with the
`retry-max-attempts` input. You can also disable retries altogether by setting
`disable-retry: true`.

## Special Characters Workaround

Uncommonly, the secret access key returned by STS will contain certain special
characters (like '-', '+', '/', or '%'). This can cause errors with some
services, like
[AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-troubleshooting.html#tshoot-signature-does-not-match)
which will return a SignatureDoesNotMatch error in these cases. Setting
`special-characters-workaround: true` will test the credentials fetched by STS
against the regex `/[!@#$%^&*()_+\-=[\]{};':"\\|,.<>/?]+/`; the action will then
retry until it fetches credentials which don't match that regex.

## Unset Current Env Credentials

If you'd like to ensure that the existing environment doesn't interfere with a
run of this action, you can set `unset-current-env-credentials: true`. This will
unset any existing environment credentials before running as usual.

## Use Existing Credentials

If you'd like to use existing credentials before trying to assume new
credentials, set `use-existing-credentials: true` . The action will check for
credentials using each `credential-source` inputted in order, and exit if it
finds valid credentials. If none are found, it will fetch new credentials as
normal.

## Account Allowlist

The `allowed-account-ids` input allows you to set up an allowlist of AWS Account
IDs (as a comma-delimited list). If this input is set and the action receives
credentials for an account that's not on the allowlist, the action run will
fail.

## Action Run Timeout

Sometimes, the action can hang when failing (instead of throwing an error). If
you're running into this scenario, the `action-timeout-s` input might be
helpful. You provide a value (in seconds) to this input; the action will then
fail if it runs for longer than this time.

## Mask Account ID

By default, your account ID is not masked in workflow logs (since AWS does not
consider account IDs to be sensitive information). However, if you would like,
you can set `mask-aws-account-id: true` to mask it in logs.

## External IDs

You may set the
[external ID](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html)
with the `role-external-id` input.

## Use Environment Variables as Input Values

If you'd like, you can have the action read all its input values from the
environment. Enable this behavior by setting `translate-env-variables: true`.
Priority is given to explicitly set inputs. Use this option with caution; if
your environment is set by other actions, this option may cause unexpected
behavior.

## Action Cleanup

By default, the action runs a post-job cleanup step that removes credentials
from the environment. (Specifically, it exports a new value of '' for all
environment variables that were output; cleanup only occurs if env vars were
written). If you'd like to disable this, set `aws-skip-cleanup-step: true`. NOTE
THAT THIS SHOULD BE USED WITH CAUTION; disabling cleanup can put you at risk of
leaking your credentials.

## Deprecated Options

Some input flags are deprecated; they still work for now (but are not guaranteed
to be supported in future versions).

### Force skip OIDC

The `force-skip-oidc` input was used to force the action to not use OIDC; it
has been replaced by the `credential-source` input. Now, the action will not
attempt to use OIDC unless OIDC was explicitly specified as a
`credential-source` to try.

### Role Chaining Option

The `role-chaining` input was used to specify that existing env credentials
should be used to assume another role. This is no longer necessary.

<!-- TODO add old output variables here -->

<!-- TODO ADD OLD OPTIONS TABLE HERE -->