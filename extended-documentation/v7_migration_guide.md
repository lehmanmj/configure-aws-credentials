# Migrating to v7

## Notable Changes (maybe breaking or maybe not? this is a WIP)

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
