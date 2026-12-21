# FlagMark Action consumer

Disposable public consumer repository for the FlagMark verification composite
Action at `.github/actions/flagmark-verify`.

The pull request workflow references the Action at the immutable full commit
`3208c1a143d65c302774eb37563afd3d3d10a6b4` of `shihaab453/flagmark` and runs
five verification jobs plus an outcome recorder:

- `clean-experiment` validates `fixtures/clean-experiment` with the published
  `0.2.0a2` version pin.
- `clean-source-revision` validates `fixtures/clean-experiment` by building the
  pinned FlagMark source revision.
- `findings-experiment` validates `fixtures/findings-experiment`, which has an
  altered `runs/tuned/metrics.json` value.
- `error-missing-path` validates the missing `fixtures/missing-experiment`
  path.
- `error-invalid-scope` passes the invalid scope `bogus`.
- `record-outcomes` asserts the documented job results and Action outputs.

No secrets are used. Every workflow job runs on `ubuntu-latest`.

## Pull request trigger

The workflow runs on `pull_request`. This pull request adds this note so the
verification jobs execute on a genuine pull request event.
