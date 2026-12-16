<!-- TODO: fix naming re: 'input'; call it 'option?' 'config flag?' -->
<!-- TODO: Throw for invalid inputs? E.g. throw if user put in negative seconds
for timeout input, etc.-->
<!-- TODO: note deprecation of global job timeout variable (replaced by GH
setting you can set directly in workflow file) -->
<!-- TODO: default to STS/client timeout? probably makes more sense to have this
on by default and allow ppl to turn it off if they need, right? -->

# Configure AWS Credentials

Configure AWS Credentials is an Action that simplifies authenticating to AWS.
Use it to make AWS Credentials available to your other actions/workflows.

> [!NOTE]
> Version 7 of this Action made big changes to the configuration. See THIS DOC
> TODO INSERT LINK for notes on the changes and a migration guide.

## Getting Started

We recommend using GitHub OIDC for most common setups. Check out the
[Quickstart Guide](#github-oidc-quickstart) to get started, or read on for other
authentication scenarios.

We also recommend that all users follow our
[security recommendations](#security-recommendations).

There are a lot of ways you can authenticate with AWS, and this action supports
most of them. Supply Configure AWS Credentials with one or more credential
sources, and we authenticate using the methods you specify and deliver the
resulting AWS session credentials to one or more of our supported credential
destinations. This allows you to build complex authentication scenarios for any
of your workflows.

To learn more about the action, read about the options for
[credential outputs](#outputs), look at our other
[supported credential sources](#input-credential-sources), or see our
[options reference](#options-reference) for all other configurable settings.

If you have problems, check out the [troubleshooting](#troubleshooting) section.

<details>
<summary>README Table of Contents:</summary>

- GitHub OIDC (Quickstart)
- Other Common Scenarios
    - Role Chaining
    - Self Hosted Runners
- Security Recommendations
- Input Credential Sources
    - OIDC
    - Web Identity Token Files
    - Container Credential Provider
    - Instance Metadata Service
    - env
    - Explicit Credentials
    - Profile
- Output Options
    - Environment
    - Step Outputs
    - Profiles
- Options Reference
- Troubleshooting
- Miscellaneous

</details>

## GitHub OIDC (Quickstart)

We recommend using
[GitHub's OIDC provider](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
to get short-lived AWS credentials needed for your actions. When using OIDC, you
configure IAM to accept JWTs from GitHub's OIDC endpoint. This action will then
create a JWT unique to the workflow run using the OIDC endpoint, and it will use
the JWT to assume the specified role with short-term credentials.

Steps:

1. Set up an IAM Identity Provider in your AWS Account:
    - Provider Type: OIDC
    - Provider URL: <https://token.actions.githubusercontent.com>
    - Audience: sts.amazonaws.com
    - or run the AWS CLI command

    ```bash
    aws iam create-open-id-connect-provider --url https://token.actions.githubusercontent.com --client-id-list sts.amazonaws.com
    ```

2. Create an IAM Role
    - Select `Custom trust policy` and paste the following

    ```yaml
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Principal": {
                    "Federated": "arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
                },
                "Action": "sts:AssumeRoleWithWebIdentity",
                "Condition": {
                    "StringEquals": {
                        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
                        "token.actions.githubusercontent.com:sub": "repo:<GITHUB_ORG>@<ORG_ID>/<GITHUB_REPOSITORY>@<REPO_ID>:ref:refs/heads/<GITHUB_BRANCH>"
                    }
                }
            }
        ]
    }
    ```

    - note that the `ORG_ID` and `REPO_ID` can be found in the repo's Settings >
    Actions > OIDC; the `Default subject claim prefix` can replace everything in
    the trust policy's `sub` before `:ref...`
    - Assign any role policies that you need to the role.
3. Add the following to a workflow file

    ```yaml
   # Need ID token write permission to use OIDC
   permissions:
     id-token: write

   jobs:
     run_job_with_aws:
       runs-on: ubuntu-latest
       steps:
         - name: Configure AWS Credentials
           uses: aws-actions/configure-aws-credentials@v7.0.0
           with:
              role-to-assume: <Role ARN you created in step 2>
              aws-region: <AWS Region you want to use>
              credential-source: ['oidc']
              output-method: ['env']
         - name: Additional steps
           run: |
             # Your commands that require AWS credentials
             aws sts get-caller-identity
   ```

(This configuration has OIDC as the credential source and env as the destination
, so we'll use GitHub's OIDC provider to fetch a token, authenticate with IAM,
and deliver standard AWS session credentials (link) to the runner's environment)

4. Your role session's credentials will be exported to the environment of the
  workflow. (AWS_REGION, AWS_DEFAULT_REGION, AWS_ACCESS_KEY_ID,
  AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN, AWS_EXPIRATION). Now, other jobs (or
  tools such as AWS CLI) can access them.

## Other Common Scenarios

### Role Chaining

[Role chaining](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_roles_terms-and-concepts)
is when you use one role to assume another role. Using this action to role
chain is simple; just run the action to assume your first role, and then use
the credentials returned by that first run as your credential source for the
next run.

<details>
<summary>Role Chaining Example</summary>

```yaml
  # Need ID token write permission to use OIDC
  permissions:
    id-token: write

  jobs:
    run_job_with_aws:
      runs-on: ubuntu-latest
      steps:
        - name: Get Credentials for Role A
          uses: aws-actions/configure-aws-credentials@v7.0.0
          with:
            role-to-assume: roleA
            aws-region: us-west-2
            credential-source: ['oidc']
            output-method: ['env']
        - name: Do some stuff
          run: |
            # Your commands that require roleA
            aws sts get-caller-identity
            ...
        - name: Get Credentials for Role B
          uses: aws-actions/configure-aws-credentials@v7.0.0
          with:
            role-to-assume: roleB         #trust policy of roleB should allow assumption by roleA
            aws-region: us-west-2
            credential-source: ['env']    #since first run of the action exported roleA's creds to env vars
            output-method: ['env']
        - name: Do some more stuff
          run: |
            # Your commands that require roleB
            aws sts get-caller-identity
            ...
   ```

</details>

### Self-Hosted Runners

If you are running GitHub Actions in a self-hosted runner using an AWS Service
(such as EKS, EC2, or ECS) and you have properly configured the service,
credentials are already available via the standard AWS SDKs and CLI without
running this action at all. (The AWS CLI will fetch credentials using the
AWS_CONTAINER_CREDENTIALS_FULL_URI or AWS_CONTAINER_CREDENTIALS_RELATIVE_URI
environment variables). However, you may still want to use this action if you
need to export those credentials for use with other tools in your workflow. You
may also want to use this action in scenarios where you need to use that
'default' role to assume another role.

These scenarios will probably involve using the `Web Identity Token File`,
`Container Credential Provider`, or `Instance Metadata Service` credential
sources.

To export credentials, simply run the action with `role-to-assume` set to the
default role of the container (and the appropriate credential source/output
method).

To assume another role from the default role, just run the action with
`role-to-assume` set to the other role (and the appropriate credential source).

## Security Recommendations

- Use temporary credentials when possible. OIDC is recommended because it
  provides temporary credentials and it's easy to set up.
- If you must use long-lived credentials, be sure to periodically rotate them.
- Use
  [conditions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#use-policy-conditions)
  to restrict role access to only the workflows which should have access.
- Do not store credentials in your repository's code. Consider using
  [git-secrets](https://github.com/awslabs/git-secrets) to prevent committing
  secrets to your repository.
- [Grant least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege)
  to your workflows. Grant only those permissions that are necessary for the
  workflow to run.
- [Monitor the activity](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#keep-a-log)
  of the credentials used in workflows.
- Store sensitive information in a secure way, such as using
  [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) or
  [GitHub Secrets][gh-secrets].
- Be especially careful about running Actions in non-ephemeral environments, or
  [triggering workflows on `pull_request_target`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request_target)
  events.
- Follow [GitHub's security best practices][gh-security] for using third-party
  actions.

[gh-secrets]:
  https://docs.github.com/en/actions/security-guides/encrypted-secrets
[gh-security]:
  https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions

## Input Credential Sources

Two inputs are required for this action. First, an `aws-region` must always be
specified. Second, you must specify one or more credential sources for the
action to use. These credential sources are provided as an array of strings in
the `credential-source` input.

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

### OIDC

The OIDC option will create a JSON Web Token (JWT) using GitHub's OIDC endpoint,
and then use that JWT to assume the specified role (using
AssumeRoleWithWebIdentity). You must have created an IAM Identity Provider that
trusts GitHub's OIDC endpoint in your AWS account.

When using OIDC, your job needs to have the `id-token: write` permission.

#### Audience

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

#### Claims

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

##### Immutable subject claims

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

### Web Identity Token File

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

### Container Credential Provider

This option should be used with
[ECS task IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)
or [EKS Pod Identities](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html).

Just follow the AWS guide to setting up your task role or Pod Identity, then use
this input option on a self-hosted runner; no additional setup or inputs are
required.

### Instance Metadata Service

This option allows you to assume the IAM Role associated with your EC2 instance.
Just follow the
[AWS guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/attach-iam-role.html)
to attaching an IAM role to an instance, and then use this input option on a
self-hosted runner; no additional setup or inputs are required.

Read more about [IAM Roles for
EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html).

### Env <!-- markdownlint-disable-line no-duplicate-heading -->

The env option will read `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
`AWS_SESSION_TOKEN`, and `AWS_CREDENTIAL_EXPIRATION` from your environment.
(Note that the access key id and secret access key are always required. The
session token and credential expiration are only required when using the action
to assume a role). The action will then use those credentials to assume the role
you provide as the `role-to-assume` input. Use env for assuming another role
when a first role's credentials are in the environment. Using env can be helpful
for role chaining.

### Explicit Credentials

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

See the [step section](#step) of Outputs for an example of using step outputs
to assume a second role with explicit credentials from a first.

### Profile <!-- markdownlint-disable-line no-duplicate-heading -->

The profile option will attempt to use the credentials from the specified
`source-profile-name` to assume the role you provide. The action will check the
`~/.aws/credentials` and `~/.aws/config` files (or whichever files are specified
in the `AWS_SHARED_CREDENTIALS_FILE` and `AWS_CONFIG_FILE` environment
variables).

## Outputs

At the end of a run of this action, credentials are exported. You may choose
one (or more) of three options for how to export your credentials.

The `output-method` variable is used to decide which output method to use. It
takes an array of strings. The supported output methods are:

- 'env'
- 'step'
- 'profile'

### Env <!-- markdownlint-disable-line no-duplicate-heading -->

'env' exports credentials as environment variables. We recommend this method
since the AWS CLI will automatically read environment variables and since the
environment of a GitHub-hosted Action Runner is ephemeral (making it less likely
that you accidentally leak your credentials)

The following variables are exported to the env after a successful run:

- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- AWS_SESSION_TOKEN
- AWS_ACCOUNT_ID
- AWS_REGION
- AWS_DEFAULT_REGION
- AWS_EXPIRATION
    - (The expiration time for the provided credentials)
- AWS_PROFILE
    - (The name of the profile written to; only output if you also selected
    profile as an output method)

### Step

The 'step' output method exports credentials as
[step outputs](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#steps-context)
. Note that step outputs cannot be directly passed into the AWS CLI (since it
takes env variables); you must explicitly pass in these step outputs to tools
which need the credentials. This option can be useful if you would like to role
chain, or if you have several distinct roles to assume in the same action and
you want to ensure they are kept separate.

The following variables are exported as step outputs after a successful run:

- aws-account-id
- aws-access-key-id
- aws-secret-access-key
- aws-session-token
- aws-expiration
    - (The expiration time for the provided credentials)
- aws-profile
    - (The name of the profile written to; only output if you also selected
    profile as an output method)

<details>
<summary>Example: role chains without modifying environment</summary>

```yaml
  # Need ID token write permission to use OIDC
  permissions:
    id-token: write

  jobs:
    step_outputs_example:
      runs-on: ubuntu-latest
      steps:
        - name: Get Credentials for Role A
          id: role-A-creds
          uses: aws-actions/configure-aws-credentials@v7.0.0
          with:
             role-to-assume: roleA
             aws-region: us-west-2
             credential-source: ['oidc']
             output-method: ['step']
        - name: Get Credentials for Role B
          id: role-B-credentials
          uses: aws-actions/configure-aws-credentials@v7.0.0
          with:
            role-to-assume: roleB
            aws-region: us-west-2
            credential-source: ['explicit-credentials']
            output-method: ['env']
            aws-access-key-id: ${{ steps.role-A-creds.outputs.aws-access-key-id }}
            aws-secret-access-key: ${{ steps.role-A-creds.outputs.aws-secret-access-key }}
            aws-session-token: ${{ steps.role-A-creds.outputs.aws-session-token }}
        - name: Do some stuff with Role B
          run: |
            # Your commands that require roleB
            aws sts get-caller-identity
          ## cli call uses Role B credentials since they're in the environment
   ```

</details>

### Profile <!-- markdownlint-disable-line no-duplicate-heading -->

The 'profile' output method writes credentials to configuration files. Profiles
are useful since they can be passed as arguments to the AWS CLI. This output
method can be useful for assuming several distinct roles in the same action
(while keeping them separate).

> [!CAUTION]
> Writing to the AWS configuration file means that credentials will
> persist in the execution environment even after the action cleanup step. Use
> extreme care to ensure that this is safe in your environment and you do not
> leak valid credentials unintentionally. Writing to configuration files is
> intended for unusual authentication scenarios.

Specify the name of the profile to write to with the `output-profile-name`
variable. The profile name cannot contain whitespace, square brackets, or
slashes.

By default, the action will error out if your specified profile name already
exists in your configuration files (to prevent unintentional overwriting). To
overwrite an existing profile anyways, run the action with
`overwrite-output-profile: true`.

Credentials are written to `~/.aws/credentials` and `~/.aws/config` files (or
whichever files are specified in the `AWS_SHARED_CREDENTIALS_FILE` and
`AWS_CONFIG_FILE` environment variables). If these files don't exist, they will
be created.

*Note: When writing profiles, the action will preserve existing profile sections
in the credentials and config files. However, comments in these files will not
be preserved.*

The following variables will be written to the `credentials` file:

- aws_access_key_id
- aws_secret_access_key
- aws-session-token

Also, the `region` variable will be written to the `config` file.

<details>
<summary>Example: Multiple Distinct Profiles</summary>

  ```yaml
    - name: Configure AWS Credentials for Dev
      uses: aws-actions/configure-aws-credentials@v7.0.0
      with:
        aws-region: us-east-1
        role-to-assume: arn:aws:iam::111111111111:role/dev-role
        output-method: ['profile']
        output-profile-name: dev
        credential-source: ...
    - name: Configure AWS Credentials for Prod
      uses: aws-actions/configure-aws-credentials@v7.0.0
      with:
        aws-region: us-west-2
        role-to-assume: arn:aws:iam::222222222222:role/prod-role
        output-method: ['profile']
        output-profile-name: prod
        credential-source: ...
    - name: Use multiple profiles
      run: |
        # Check caller identity for dev account
        aws sts get-caller-identity --profile dev

        # Check caller identity for prod account
        aws sts get-caller-identity --profile prod

        # Deploy to dev using CDK
        cdk deploy --profile dev
        ...
  ```

This example shows how profiles can be useful for assuming multiple distinct
roles which are used for different purposes in a single workflow.

</details>

## Options Reference

The three required input options are `aws-region`, `credential-source`, and
`output-method`. Also, almost all runs of the action will include a
`role-to-assume`. (If you run the action with a `aws-access-key-id` and
`aws-secret-access-key` but no `role-to-assume`, the action will simply verify
that the access key is valid; no new credentials will be returned).

Here are some other ways the action can be configured.

### Role Session Names

A
[role session name](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html#condition-keys-sts)
can be specified using the `role-session-name` input. Role session names can
make auditing your logs easier. If no input is provided, a default role session
name of `GitHubActions` will be used.

*Note: you might find it helpful to set the `role-session-name` to
`${{ github.run_id }}` so as to clarify in audit logs which AWS actions were
performed by which workflow run.*

### Session Tagging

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

#### Disable tagging

You can disable tagging by setting `role-skip-session-tagging` to true.

#### Session Tag Chaining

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

#### Custom session tags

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

### Using an HTTP Proxy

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

#### No Proxy

When you are using an HTTP Proxy, you can specify a list of hosts to bypass the
proxy with the `no-proxy` input. This input takes a comma-separated list of
hosts/domains/IPs.
<!-- TODO: fix it so that we support hosts/lowercasing? -->

### Session Policies

IAM
[Session Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html#policies_session)
allow you to limit the permission scope of the assumed role. You can use them in
this action to scope down permissions without having to make changes to the IAM
role.

#### Inline session policies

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

#### Managed session policies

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

### Custom STS endpoint

Use the `sts-endpoint` input to override the AWS STS endpoint URL. Use this to
point to an STS-compatible API (eg. MinIO, LocalStack). Most users should not
set this option and instead let the SDK derive the correct endpoint from the
specified region.

### Role Duration

The default duration when assuming a role is 1 hour. You can change this by
setting the `role-duration-seconds` input. Acceptable values range from 15
minutes (900 seconds) to 12 hours (43200 seconds).

### Retries

By default, this action retries a failing STS call up to 12 times (with
exponential backoff). If you'd like, you can set the number of retries with the
`retry-max-attempts` input. You can also disable retries altogether by setting
`disable-retry: true`.

### Special Characters Workaround

Uncommonly, the secret access key returned by STS will contain certain special
characters (like '-', '+', '/', or '%'). This can cause errors with some
services, like
[AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-troubleshooting.html#tshoot-signature-does-not-match)
which will return a SignatureDoesNotMatch error in these cases. Setting
`special-characters-workaround: true` will test the credentials fetched by STS
against the regex `/[!@#$%^&*()_+\-=[\]{};':"\\|,.<>/?]+/`; the action will then
retry until it fetches credentials which don't match that regex.

### Unset Current Env Credentials

If you'd like to ensure that the existing environment doesn't interfere with a
run of this action, you can set `unset-current-env-credentials: true`. This will
unset any existing environment credentials before running as usual.

### Use Existing Credentials

If you'd like to use existing credentials before trying to assume new
credentials, set `use-existing-credentials: true` . The action will check for
credentials using each `credential-source` inputted in order, and exit if it
finds valid credentials. If none are found, it will fetch new credentials as
normal.

### Account Allowlist

The `allowed-account-ids` input allows you to set up an allowlist of AWS Account
IDs (as a comma-delimited list). If this input is set and the action receives
credentials for an account that's not on the allowlist, the action run will
fail.

### Action Run Timeout

Sometimes, the action can hang when failing (instead of throwing an error). If
you're running into this scenario, the `action-timeout-s` input might be
helpful. You provide a value (in seconds) to this input; the action will then
fail if it runs for longer than this time.

### Mask Account ID

By default, your account ID is not masked in workflow logs (since AWS does not
consider account IDs to be sensitive information). However, if you would like,
you can set `mask-aws-account-id: true` to mask it in logs.

### External IDs

You may set the
[external ID](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html)
with the `role-external-id` input.

### Use Environment Variables as Input Values

If you'd like, you can have the action read all its input values from the
environment. Enable this behavior by setting `translate-env-variables: true`.
Priority is given to explicitly set inputs. Use this option with caution; if
your environment is set by other actions, this option may cause unexpected
behavior.

### Action Cleanup

By default, the action runs a post-job cleanup step that removes credentials
from the environment. (Specifically, it exports a new value of '' for all
environment variables that were output; cleanup only occurs if env vars were
written). If you'd like to disable this, set `aws-skip-cleanup-step: true`. NOTE
THAT THIS SHOULD BE USED WITH CAUTION; disabling cleanup can put you at risk of
leaking your credentials.

### Deprecated Options

Some input flags are deprecated; they still work for now (but are not guaranteed
to be supported in future versions).

#### Force skip OIDC

The `force-skip-oidc` input was used to force the action to not use OIDC; it
has been replaced by the `credential-source` input. Now, the action will not
attempt to use OIDC unless OIDC was explicitly specified as a
`credential-source` to try.

#### Role Chaining Option

The `role-chaining` input was used to specify that existing env credentials
should be used to assume another role. This is no longer necessary.

<!-- TODO add old output variables here -->

<!-- TODO ADD OLD OPTIONS TABLE HERE -->

## Troubleshooting

TODO FLESH THIS SECTION OUT

Here are commonly encountered problems and ways to fix them:

- Role assumption is failing and role name starts with 'GitHub'
    - known limitation, change the role name
- SignatureDoesNotMatch error
    - set `special-character-retry: true`
- action hangs
    - set `action-timeout-s` so the action fails instead of hanging
      (THIS IS BEING REMOVED)
    - set `aws-client-timeout-ms` so that all AWS calls have a timeout (and can
      retry instead of hanging)
- generic couldn't assume role errors
    - ensure that the role's trust policy is configured correctly
    - if you're using OIDC, ensure that your `sub` claim is in the correct
      format for your repo

## Miscellaneous

### Compatibility with non-GitHub Actions environments

This action has been successfully tested with
Codeberg/[Forgejo Actions](https://forgejo.org/docs/next/user/actions/overview/)
and should be generally compatible with any CI/CD environment that sets the
correct `GITHUB_` environment variables. For use with Forgejo, please review
the
[runner differences with GitHub's action runners][forgejo-gh-differences].

[forgejo-gh-differences]:
  https://forgejo.org/docs/next/user/actions/github-actions/#known-list-of-differences
The main difference to be aware of is that Forgejo uses the
`enable-openid-connect` flag to enable OIDC instead of GitHub's
`id-token: write` permission. Forgejo also uses a slightly different syntax for
the workflow definition file, omitting some subkeys.

For OIDC use, the issuer name for the IAM IdP for GitHub Actions is
`token.actions.githubusercontent.com`. For Forgejo Actions it is
`[forgejo instance url]/api/actions`. As an example, Codeberg would use
`codeberg.org/api/actions` as the issuer URL when configuring the IAM Identity
Provider. The audience would still be `sts.amazonaws.com` by default.

### License

This code is made available under the MIT license.

### Security Disclosures

If you would like to report a potential security issue in this project, please
do not create a GitHub issue. Instead, please follow the instructions
[on the vulnerability reporting page](https://aws.amazon.com/security/vulnerability-reporting/)
or [email AWS security](mailto:aws-security@amazon.com) directly.

### Versioning

Starting with version 5.0.0, this action uses semantic-style release tags and
[immutable releases][immutable-releases].

[immutable-releases]:
  https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/immutable-releases

A floating version tag (vN) is also provided for convenience: this tag will move
to the latest major version (vN -> vN.2.1, vM -> vM.0.0, etc.). users who have
more strict versioning or SBOM requirements should use a release tag or a SHA
since they are immutable. The `main` branch is of course unstable.
