# Migrating to v7

## Rationale

Version 7 made some big changes to how the configuration of this action works.
In short, the action now requires your authentication method (credential source)
and output method to be explicitly set (instead of the previous strategy of
trying to infer which credential source and output method to use from the
combination of input options supplied).

This change was made to make the action easier to understand. The previous
inference-based strategy led to some confusing interactions when different input
options were combined.

## Migration Helper Tool

A migration helper tool has been added to the action. When you run the action
with pre-v7 inputs, the tool automatically generates a new action config.
Confirm that the new config matches how you'd like the action to work, and you
can paste it right into your workflow file!

Or, read on to learn more about the new behavior of the action.

## Notable Changes (TODO: Improve this, make more professional, etc)

- From v7 on, environment variables are no longer translated to inputs by
  default (see issue #1335, PRs #1338 and #1961 for more documentation of this
  feature/behavior)
    - to enable this behavior, you must set `translate-env-variables: true`
- Now, when `special-characters-workaround` is set to true, the action respects
  the `disable_retries` and `max_retries` inputs
    - previously, setting this input to true would automatically set
      `disable_retries: false` and `max_retries: 12`, no matter what
      you had explicitly specified for those inputs
- The `unset-current-credentials` input has been renamed to
  `unset-current-env-credentials` to better reflect what it actually does
- Previously, the environment variables `HTTP_PROXY` and/or `HTTPS_PROXY` had
  been read (if no explicit `http-proxy` input was passed). Now, those
  environment variables are only read if `translate-env-variables` is set to
  true.
- `aws-profile` input (used for setting a profile to write creds to) has been
  renamed to `output-profile-name`
    - this is to prevent confusion with the new `source-profile-name` input
      (which reads a profile as a credential source)
- `role-chaining` input is no longer needed when using destination profiles with
  static credentials or when chaining roles
- `force-skip-oidc` input is deprecated
- `output-env-credentials` and `output-credentials` have been deprecated
- env output now also outputs AWS_EXPIRATION
- EXPLICIT OUTPUTS
- SKIP CLEANUP
- DROPPABLE TAGS REWORK
- global job timeout var is gone