# Troubleshooting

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
