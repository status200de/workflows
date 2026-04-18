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

### pr-title.yml

Validates PR titles follow [Conventional Commits](https://www.conventionalcommits.org/) format using [action-semantic-pull-request](https://github.com/amannn/action-semantic-pull-request).

**Inputs:**
| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `require-scope` | boolean | `false` | Require scope, e.g. `feat(ui): ...` |
| `types` | string | feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert | Allowed commit types (newline-separated) |
| `subject-pattern` | string | `^[a-z].+$` | Regex for subject validation |
| `subject-pattern-error` | string | `Subject must start with lowercase letter.` | Error when pattern fails |

**Example caller workflow:**

```yaml
name: PR Title Check
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

jobs:
  pr-title:
    uses: <owner>/workflows/.github/workflows/pr-title.yml@main
    with:
      require-scope: true
```