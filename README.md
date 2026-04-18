# Workflows

Reusable GitHub Actions workflows.

## Usage

Reference workflows in your repo's `.github/workflows/`:

```yaml
uses: <owner>/workflows/.github/workflows/<workflow>.yml@main
```

## Available Workflows

### dependabot-auto-merge.yml

Auto-merges Dependabot PRs for patch (and optionally minor) updates.

**Inputs:**
| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `merge-method` | string | `squash` | squash, merge, or rebase |
| `auto-merge-minor` | boolean | `false` | Also merge minor updates |

**Example caller workflow:**

```yaml
name: Dependabot auto-merge
on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # your test steps

  call-auto-merge:
    needs: [test]  # waits for CI
    uses: <owner>/workflows/.github/workflows/dependabot-auto-merge.yml@main
    permissions:
      contents: write
      pull-requests: write
    with:
      auto-merge-minor: true
```