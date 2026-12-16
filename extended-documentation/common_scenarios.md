# Common Scenarios

One of the most common scenarios is using GitHub OIDC to output role session
credentials to the environment (see the README's
[Quickstart Guide](../NEW_README.md#github-oidc-quickstart) for instructions on
that scenario); this file contains instructions for how to use the action for
some other common scenarios.

## Role Chaining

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

## Self-Hosted Runners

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
