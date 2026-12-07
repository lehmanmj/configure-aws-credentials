> [!NOTE]
> If you used this action before the release of v7 (released on TODO INSERT DATE), see THIS DOC TODO INSERT LINK for
> notes on the changes and a migration guide.

# Configure AWS Credentials
Configure AWS Credentials is an Action that simplifies authenticating to AWS in GitHub Actions. Use it to make AWS
Credentials available to your other actions/workflows.

#### Versioning
Starting with version 5.0.0, this action uses semantic-style release tags and
[immutable releases][immutable-releases].

[immutable-releases]:
  https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/immutable-releases

A floating version tag (vN) is also provided for convenience: this tag will move to the latest major version (vN ->
vN.2.1, vM -> vM.0.0, etc.).

We recommend users pin to a release tag or SHA as the `main` branch is not guaranteed to be stable.

## Getting Started
To start using Configure AWS Credentials, follow our [Quickstart guide](#github-oidc-quickstart) for GitHub OIDC.

We also recommend that all users follow our [security recommendations](#security-recommendations).

To learn more about the action, read about the options for [credential outputs](#outputs), look at our other
[supported credential sources](#input-credential-sources), or see our [options reference](#options-reference) for all
other configurable settings.

Table of Contents:
- GitHub OIDC (Quickstart)
- Input Credential Sources
    - OIDC and Web Identity Token Files
        - Web Identities
        - Files
    - Explicit Credentials
        - Sources
            - Explicitly Passed In
            - Check Env?
        - Types
            - Access Key ID, Secret Access Key (assume user)
            - Access Key ID, Secret Access Key, Session Token (assume role)
            - Profile
    - Instance Metadata Service
    - Container Credential Provider
- Output Options
    - Environment
    - Step Outputs
    - Profiles
- Security Recommendations
- Options Reference 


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
    - Provider URL: https://token.actions.githubusercontent.com
    - Audience: sts.amazonaws.com
    - or run the AWS CLI command 
    `aws iam create-open-id-connect-provider --url https://token.actions.githubusercontent.com --client-id-list sts.amazonaws.com`
2. Create an IAM Role
    - Select `Custom trust policy` and paste the following
    ```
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
    - note that the `ORG_ID` and `REPO_ID` can be found in the repo's Settings > Actions > OIDC; the `Default subject
    claim prefix` can replace everying in the trust policy's `sub` before `:ref...`
    - Add any permissions to the role that you need.
3. Add the following to a workflow
    ```yaml
   # Need ID token write permission to use OIDC
   permissions:
     id-token: write

   jobs:
     run_job_with_aws:
       runs-on: ubuntu-latest
       steps:
         - name: Configure AWS Credentials
           uses: aws-actions/configure-aws-credentials@v6.3.2
           with:
              role-to-assume: <Role ARN you created in step 2>
              aws-region: <AWS Region you want to use>               #required
              credential-source: ['OIDC']
         - name: Additional steps
           run: |
             # Your commands that require AWS credentials
             aws sts get-caller-identity
   ``` 
4. Your role's GitHub credentials will be exported to the environment of the workflow. (AWS_REGION, AWS_DEFAULT_REGION,
AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN). Now, other jobs (or tools such as AWS CLI) can access
them.

## Input Credential Sources
Two inputs are required for this action. First, an `aws-region` must always be specified. Second, you must specify one
or more credential sources for the action to use. These credential sources are provided as an array of strings in the
`credential-source` input. 

*The action will technically still work if the `credential-source` is omitted; however, this syntax is deprecated and
may be removed in the future. We recommend that all users specify a `credential-source`.*


Our supported credential sources are:
- 'OIDC'
- 'Web Identity Token File'
  - used for EKS IRSA
- 'Container Credential Provider'
  - used for EKS Pod Identity and ECS Task IAM Role
- 'Instance Metadata Service'
  - used for EC2 instance profiles
- 'Env'
  - Checks the environment for credentials
- 'Explicit Credentials'
  - uses existing credentials (explicitly provided as inputs for this step); use with GitHub Secrets or Step Outputs of
  an earlier run of this action (to role chain)
- 'Profile'
  - read a profile from aws config files

Note that you can provide a chain of multiple credential sources in the array; the action will try the first credential
source, falling back to the second if the first doesn't work, and so on.
For example:
```yaml
uses: aws-actions/configure-aws-credentials@v7
with:
  role-to-assume: MyRole
  aws-region: us-west-2
  credential-source: ['OIDC', 'env', 'Container Credential Provider']
```
This example would try to assume the role using OIDC; if OIDC didn't work, it would attempt to use environment
credentials. If environment credentials didn't work, it would attempt to use the Container Credential Provider (and
fail if that also failed).

#### OIDC
The OIDC option will create a JWT using GitHub's OIDC endpoint, and then use that JWT to assume the specified role
(using AssumeRoleWithWebIdentity). You must have created an IAM Identity Provider that trust's GitHub's OIDC endpoint
in your AWS account.

##### Audience

##### Claims and scoping permissions

#### Web Identity Token File
The Web Identity Token File option reads a JWT from the filepath you provide and uses that JWT to assume the specified
role (using AssumeRoleWithWebIdentity).

Example:
```yaml
jobs:
  example:
    runs-on: self-hosted-eks
    permissions:
      id-token: write
    steps:
      - uses: aws-actions/configure-aws-credentials@7
        with:
          role-to-assume: MyIRSARole
          aws-region: us-east-1
          web-identity-token-file: /var/run/secrets/eks.amazonaws.com/serviceaccount/token  # default location for Web Identity Token File on an EKS Pod
```

#### Container Credential Provider
This option should be used with
[ECS task IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) or
[EKS Pod Identities](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html).

Just follow the AWS guide to setting up your task role or Pod Identity, then use this input option on a self-hosted
runner; no additional setup or inputs are required.

#### Instance Metadata Service
This option allows you to assume the IAM Role associated with your EC2 instance. Just follow the
[AWS guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/attach-iam-role.html) to attaching an IAM role to an
instance, and then use this input option on a self-hosed runner; no additional setup or inputs are required.

Read more about IAM Roles for EC2
[here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html).

#### env
The env option will read `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, and
`AWS_CREDENTIAL_EXPIRATION` from your environment. The action will then use those credentials to assume the role you
provide as the `role-to-assume` input. Use env for assuming another role when a first role's credentials are in the
environment. Using env can be helpful for role chaining.

#### Explicit Credentials
With explicit credentials, you provide the `aws-access-key-id`, `aws-secret-access-key`, and `aws-session-token` values
as inputs to the action. The action will then use those credentials to assume the role you provide as the
`role-to-assume` input. Explicit credentials can be useful for role chaining. Note that access keys should not be 
hardcoded in your repo; store access keys as GitHub Secrets. 

INSERT SECRET EXAMPLE.

Using the `step-outputs` option for 

INSERT STEP OUTPUTS EXAMPLE.

#### Profile
The profile option will attempt to use the credentials from the specified `input-profile` to assume the role you
provide. The action will check the `~/.aws/credentials` and `~/.aws/config` files (or whichever files are specified in
the `AWS_SHARED_CREDENTIALS_FILE` and `AWS_CONFIG_FILE` environment variables).

## Outputs

This action outputs the following variables after a successful run:
- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- AWS_SESSION_TOKEN
- AWS_ACCOUNT_ID
- AWS_REGION
- AWS_DEFAULT_REGION
- AWS_EXPIRATION (The expiration time for the provided credentials)

By default, the action exports these variables to the environment. However, you may also export the outputs as step
outputs or write them to a profile. You can use any combination of the following 3 output options.

#### Environment
`output-env-credentials`. boolean; defaults to true. The AWS CLI will automatically use environment credentials, so this
option can make that more convenient. You might want to set this to false if you want to avoid overwriting your
existing environment.

#### Step Outputs
`output-credentials`: boolean; exports credentials as step outputs. Note that the AWS CLI will not pick up step outputs
by default; so you have to explicitly pass in these step outputs wherever you need them. This option can be useful if
you have several distinct roles to assume in the same action and you want to ensure they are kept separate.

Example
INSERT EXAMPLE OF ASSUMING SEVERAL ROLES

#### Profile
`aws-profile`: string; provide a name of a profile to create. writes credentials to ~/.aws/credentials and
~/.aws/config files (or whichever files are specified in the `AWS_SHARED_CREDENTIALS_FILE` and `AWS_CONFIG_FILE`
environment variables). Name cannot contain whitespace, square brackets, or slashes. When this option is set,
`output-env-credentials` will be set to false unless you manually set it to true. (If `output-env-credentials is
manually set to true while using a profile, the `AWS_PROFILE` variable will also be written to the environment). USE
PROFILES WITH CAUTION IN NON-EPHEMERAL ENVIRONMENTS (e.g. self-hosted runners)

`overwrite-aws-profile`: boolean; requires `aws-profile` to be set. when this variable is set to true, the action will
overwrite any existing profile with the same name (instead of erroring).

This output option can be useful for assuming several distinct roles in the same action (while keeping them separate).

INSERT EXAMPLE OF PROFILE OUTPUT


## Security Recommendations
- Use temporary credentials when possible. OIDC is recommended because it provides temporary credentials and it's easy
  to set up.
- If you must use long-lived credentials, be sure to periodically rotate them.
- Do not store credentials in your repository's code. Consider using
  [git-secrets](https://github.com/awslabs/git-secrets) to prevent committing secrets to your repository.
- [Grant least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege)
  to your workflows. Grant only those permissions that are necessary for the workflow to run.
- [Monitor the activity](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#keep-a-log) of the
  credentials used in workflows.
- Store sensitive information in a secure way, such as using
  [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) or [GitHub Secrets][gh-secrets].
- Be especially careful about running Actions in non-ephemeral environments, or
  [triggering workflows on `pull_request_target`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request_target)
  events.
- Follow [GitHub's security best practices][gh-security] for using third-party actions.
- Set `translate-env-variables` to false if the [AWS environment variables][env] or the
  [action input variables](./README.md#inputs-as-environment-variables) in your runner are set by other processes to
  prevent unexpected behavior.

[gh-secrets]:
  https://docs.github.com/en/actions/security-guides/encrypted-secrets
[env]:
  https://docs.aws.amazon.com/sdkref/latest/guide/settings-reference.html#EVarSettings
[gh-security]:
  https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions


## Options Reference
The two required input options are `aws-region` and `credential-source`. Also, almost all Credential Sources require a
`role-to-assume`. (The one exception is using `Env`, `Explicit Credentials`, or a `Profile` to assume an IAM User
instead of a role.)

Here are some other ways the action can be configured.

#### Role Session Names
A [role session name](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html#condition-keys-sts)
can be specified using the `role-session-name` input. Role session names can make auditing your logs easier. If no
input is provided, a default role session name of `GitHubActions` will be used.

#### Session Tagging
