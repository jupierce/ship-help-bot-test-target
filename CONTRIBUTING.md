# Contributing

This repository's CI runs on Prow (OpenShift CI). Each presubmit job reports
on the pull request as a `ci/prow/<job>` commit status, for example
`ci/prow/e2e-aws-operator`.

## When a job fails

- If the change caused the failure, fix it and push.
- If the failure is a flake or an infrastructure problem the change did not
  cause (the job's pods never started, a lease or quota error, a cluster that
  failed to install), rerun it with a `/retest` comment on the pull request
  (reruns every failed job) or `/test <job>` (one job), for example
  `/test e2e-aws-operator`.
