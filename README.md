# OtisPresley Shared GitHub Configuration

Shared organization/user GitHub defaults and reusable workflows.

## Reusable Workflow: `hacs-common.yaml`

Single auto-detecting workflow for all HACS repositories (`integration`, `plugin`, `theme`, `template`, `appdaemon`, `python_script`). Powered by [OtisPresley/hacs-conformance](https://github.com/OtisPresley/hacs-conformance).

```yaml
name: HACS Common Checks

on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

jobs:
  checks:
    uses: OtisPresley/.github/.github/workflows/hacs-common.yaml@main
    with:
      profile: strict
```
