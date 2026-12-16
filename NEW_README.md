<!-- TODO: fix naming re: 'input'; call it 'option?' 'config flag?' -->
<!-- TODO: Throw for invalid inputs? E.g. throw if user put in negative seconds
for timeout input, etc.-->
<!-- TODO: note deprecation of global job timeout variable (replaced by GH
setting you can set directly in workflow file) -->
<!-- TODO: default to STS/client timeout? probably makes more sense to have this
on by default and allow ppl to turn it off if they need, right? -->
<!-- TODO: set out simple steps; (for non-quickstart scenarios) -->

# Configure AWS Credentials

Configure AWS Credentials is an Action that simplifies authenticating to AWS.
Use it to make AWS Credentials available to your other actions/workflows.

There are a lot of ways you can authenticate with AWS, and this action supports
most of them. Supply Configure AWS Credentials with one or more credential
sources, and we authenticate using the methods you specify and deliver the
resulting AWS session credentials to one or more of our supported credential
destinations. This allows you to build complex authentication scenarios for any
of your workflows.

> [!NOTE]
> Version 7 of this Action made big changes to the configuration. See the
> [v7 Migration Guide](extended-documentation/v7_migration_guide.md) for notes
> on the changes and a migration guide.

## Getting Started

We recommend using GitHub OIDC for most common setups. Check out the
[Quickstart Guide](#github-oidc-quickstart) to get started, or read on for other
authentication scenarios.

We also recommend that all users follow our
[security recommendations](#security-recommendations).

If you'd like to learn more about how the action works, visit the
`extended-documentation` folder. It has examples of
[common authentication scenarios](extended-documentation/common_scenarios.md),
comprehensive documentation for
[credential source inputs](extended-documentation/input_credential_sources.md),
[output methods](extended-documentation/output_methods.md), and
[other options](extended-documentation/other_options.md),
and a [troubleshooting guide](extended-documentation/troubleshooting.md).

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

2. Create an IAM Role:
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
3. Add the following to a workflow file:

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

    - (This configuration has OIDC as the credential source and env as the
      destination , so we'll use GitHub's OIDC provider to fetch a token,
      authenticate with IAM, and deliver standard AWS session credentials (link)
      to the runner's environment)
4. Your role session's credentials will be exported to the environment of the
  workflow. (AWS_REGION, AWS_DEFAULT_REGION, AWS_ACCESS_KEY_ID,
  AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN, AWS_EXPIRATION). Now, other jobs (or
  tools such as AWS CLI) can access them.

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
