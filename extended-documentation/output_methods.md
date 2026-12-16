# Outputs

At the end of a run of this action, credentials are exported. You must choose
one (or more) of three options for how to export your credentials.

The `output-method` variable is used to decide which output method to use. It
takes an array of strings. The supported output methods are:

- 'env'
- 'step'
- 'profile'

*The action will still work if the `output-method` is omitted (so that old
versions of the action's configuration can work without changes). However, this
syntax is deprecated and may be removed in the future. We recommend that all
users specify a `output-method`.*

## Env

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

## Step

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

## Profile <!-- markdownlint-disable-line no-duplicate-heading -->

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
