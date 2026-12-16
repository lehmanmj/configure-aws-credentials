# Credential Sources
<!-- TODO: Make Requirements sections more better -->

When you use this action, you must supply a `credential-source`; this tells the
action which method of authentication you'd like to use.

*The action will still work if the `credential-source` is omitted (so that old
versions of the action's configuration can work without changes). However, this
syntax is deprecated and may be removed in the future. We recommend that all
users specify a `credential-source`.*

Our supported credential sources are:

- 'oidc'
- 'web-identity-token-file'
    - used for EKS IRSA
- 'container-credential-provider'
    - used for EKS Pod Identity and ECS Task IAM Role
- 'instance-metadata-service'
    - used for EC2 instance profiles
- 'env'
    - Checks the environment for credentials; can be useful for role chaining
- 'explicit-credentials'
    - uses existing credentials (explicitly provided as inputs for this step);
    use with GitHub Secrets or Step Outputs of an earlier run of this action
    (to role chain)
- 'profile'
    - read a profile from aws config files

Note that you can provide a chain of multiple credential sources in the array;
the action will try the first credential source, falling back to the second if
the first doesn't work, and so on.

For example:

```yaml
uses: aws-actions/configure-aws-credentials@v7.0.0
with:
  role-to-assume: MyRole
  aws-region: us-west-2
  credential-source: ['oidc', 'env', 'container-credential-provider']
  output-method: ['env']
```

This example would try to assume the role using OIDC; if OIDC didn't work, it
would attempt to use environment credentials. If environment credentials didn't
work, it would attempt to use the Container Credential Provider (and fail if
that also failed).

## OIDC

*Requirements:*

- `id-token: write` permission
    - job must have the `id-token: write` permission
    - if your workflow file has multiple jobs, it's recommended to scope this
      permission down to only the job which needs it

The OIDC option will create a JSON Web Token (JWT) using GitHub's OIDC endpoint,
and then use that JWT to assume the specified role (using
AssumeRoleWithWebIdentity). You must have created an IAM Identity Provider that
trusts GitHub's OIDC endpoint in your AWS account.

### Audience

When the JWT is created, an audience needs to be specified. This audience needs
to match the one that the IAM Identity Provider expects. By default, the action
uses `sts.amazonaws.com`. In some cases, like using non-default AWS partitions,
changing the audience might be necessary. Do this by setting the `audience`
input, like in the following example:

<details>
<summary>China Audience Example</summary>

```yaml
- name: Configure AWS Credentials for China region audience
  uses: aws-actions/configure-aws-credentials@v7.0.0
  with:
    audience: sts.amazonaws.com.cn
    aws-region: cn-northwest-1
    role-to-assume: arn:aws-cn:iam::123456789100:role/my-github-actions-role
    ...
```

</details>

### Claims

To align with the Amazon IAM best practice of granting least privilege, the
assume role policy document should contain a
[`Condition`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html)
that restricts which workflows can assume the role. Without any condition, any
GitHub user or repository could potentially assume the role.

GitHub provides a number of claims in the OIDC token that you can use in your
IAM policies to scope down permissions. See the GitHub and Default tabs of
[this documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html#condition-keys-wif)
to learn more about the available claims.

We recommend using at least the `sub` claim to scope down role access to only
a specific repo and branch. To find your `sub` claim, go to your repo's Settings
-> Actions -> OIDC; use the `Default subject claim prefix` there and append
`:ref:refs/heads/BRANCH-NAME` to the end of the prefix (replacing `BRANCH-NAME`
with your branch's name).

Read [GitHub's documentation][github-subject-claim-documentation] to learn more
about scoping down subject claims.

[github-subject-claim-documentation]:
  https://docs.github.com/en/actions/reference/security/oidc#example-subject-claims

> **Warning:** Avoid `ForAllValues:` in `Allow` statements. These operators
> return true when the claim is absent or misspelled, which can lead to
> unintended access. Instead, use `StringEquals` or `StringLike` operators to
> check for specific claim values.

#### Immutable subject claims

Repositories created on github.com on or after 15 July 2026, older
repositories that have opted in, and older repositories that have been renamed
since 15 July 2026, emit an [immutable `sub` claim][immutable-sub].
This claim appends the permanent numeric ID of the organization and of the
repository after each name, separated by `@`, so that a recycled org or
repository name cannot be used to mint tokens matching a stale trust policy.
For example:

```text
# Legacy (mutable) sub claim
repo:octo-org/octo-repo:ref:refs/heads/main

# Immutable sub claim
repo:octo-org@123456/octo-repo@789012:ref:refs/heads/main
```

If your trust policy matches the legacy name-only form and your repository emits
the immutable claim, `AssumeRoleWithWebIdentity` fails with `Not authorized to
perform sts:AssumeRoleWithWebIdentity`. To fix this, update the `sub` condition
to the immutable form. You can find your repository's prefix (including the
numeric IDs) in Settings > Actions > OIDC.

[immutable-sub]:
  https://docs.github.com/en/actions/reference/security/oidc#immutable-subject-claims

## Web Identity Token File

*Requirements:*

- `web-identity-token-file` input
    - this input provides the path to your web identity token
- `id-token: write` permission
    - job must have the `id-token: write` permission
    - if your workflow file has multiple jobs, it's recommended to scope this
      permission down to only the job which needs it

The Web Identity Token File option reads a JWT from the filepath you provide and
uses that JWT to assume the specified role (using AssumeRoleWithWebIdentity).
This option can be used with
[IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
(on EKS). (It may also work with other sources of JWTs).

Example:

```yaml
jobs:
  example:
    runs-on: self-hosted-eks
    permissions:
      id-token: write
    steps:
      - uses: aws-actions/configure-aws-credentials@v7.0.0
        with:
          role-to-assume: MyIRSARole
          aws-region: us-east-1
          web-identity-token-file: /var/run/secrets/eks.amazonaws.com/serviceaccount/token
          credential-source: ['web-identity-token-file']
          output-method: ['env']
```

`/var/run/secrets/eks.amazonaws.com/serviceaccount/token` is usually the
location for this file on an EKS Pod; if yours isn't located there, check the
`AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE` variable to find its location.

## Container Credential Provider

*Requirements:*

- Make sure your action is running in a properly configured ECS or EKS
  environment.

This option should be used with
[ECS task IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)
or [EKS Pod Identities][eks-pod-identities].

[eks-pod-identities]:
  https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html

Just follow the AWS guide to setting up your task role or Pod Identity, then use
this input option on a self-hosted runner; no additional setup or inputs are
required.

## Instance Metadata Service

*Requirements:*

- Make sure your action is running in a properly configured EC2 instance.

This option allows you to assume the IAM Role associated with your EC2 instance.
Just follow the
[AWS guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/attach-iam-role.html)
to attaching an IAM role to an instance, and then use this input option on a
self-hosted runner; no additional setup or inputs are required.

Read more about [IAM Roles for
EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html).

## Env

*Requirements:*

- `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in your environment
    - these environment variables are always required
- `AWS_SESSION_TOKEN` and `AWS_CREDENTIAL_EXPIRATION` in your environment
    - these environment variables are required if you provide a `role-to-assume`

The env option will read `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
`AWS_SESSION_TOKEN`, and `AWS_CREDENTIAL_EXPIRATION` from your environment.
(Note that the access key id and secret access key are always required. The
session token and credential expiration are only required when using the action
to assume a role). The action will then use those credentials to assume the role
you provide as the `role-to-assume` input. Use env for assuming another role
when a first role's credentials are in the environment. Using env can be helpful
for role chaining.

## Explicit Credentials

*Requirements:*

- `aws-access-key-id` and `aws-secret-access-key` inputs
    - these inputs are always required.
- `aws-session-token` input
    - this input is required if you provide a `role-to-assume`

With explicit credentials, you provide the `aws-access-key-id`,
`aws-secret-access-key`, and `aws-session-token` values as inputs to the action.
The action will then use those credentials to assume the role you provide as the
`role-to-assume` input. Explicit credentials can be useful for role chaining.
Note that access keys should not be hardcoded in your repo.
[GitHub Secrets][github-secrets-reference] are useful for safely storing access
keys.

[github-secrets-reference]:
  (https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets).

<details>
<summary>Example: assuming a role with credentials from GitHub Secrets</summary>

```yaml
  steps:
    - name: Assume role from secrets
      uses: aws-actions/configure-aws-credentials@v7.0.0
      with:
        role-to-assume: myRoleToAssume
        aws-region: us-west-2
        credential-source: ['explicit-credentials']
        output-method: ['env']
        aws-access-key-id: ${{ secrets.MY_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.MY_SECRET_ACCESS_KEY }}
    - name: Do some stuff
      run: |
        # Your commands that require credentials
        aws sts get-caller-identity
   ```

</details>

See the [step section](outputs.md#step) of Outputs for an example of using step
outputs to assume a second role with explicit credentials from a first.

## Profile

*Requirements:*

- `source-profile-name` input

The profile option will attempt to use the credentials from the specified
`source-profile-name` to assume the role you provide. The action will check the
`~/.aws/credentials` and `~/.aws/config` files (or whichever files are specified
in the `AWS_SHARED_CREDENTIALS_FILE` and `AWS_CONFIG_FILE` environment
variables).
