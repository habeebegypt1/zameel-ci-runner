# zameel-ci-runner

Public, and empty on purpose: this repository exists only so the app's analyze
and test gate can run on a public runner's free minutes while the private
repository's allowance is exhausted.

- The workflow checks out `habeebegypt1/zameel-app` read-only with `APP_READ_TOKEN`
  (fine-grained, Contents: read on that repository only).
- It is `workflow_dispatch` only. No pull_request trigger, so no fork can run it
  or reach the token.
- Nothing is uploaded: no artifacts, no source in logs, no build output.
