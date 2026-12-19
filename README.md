# infra-workflow

Reusable GitHub Actions workflow for Synthetiq BYOI infrastructure: **plan on PR,
apply on merge**, with no long-lived credentials.

Two reusable workflows:

- **`plan-apply.yml`:** plans on every pull request that changes `_infra/`, and applies on merge to `main`.
- **`configure.yml`:** run once after the bootstrap stack (Launch Stack) is created. It writes `_infra/` from the stack's outputs and pushes a branch to open as the first pull request.

Your infra repo calls them (see [`SynthetiqAI/infra-template`](https://github.com/SynthetiqAI/infra-template) for a ready-to-use starting point):

```yaml
name: synthetiq-infra
on:
  pull_request:
    paths: ["_infra/**"]
  push:
    branches: [main]
    paths: ["_infra/**"]
permissions:
  id-token: write       # OIDC for AWS and Synthetiq
  contents: write       # plan commits the reviewed changeset to the PR branch
  pull-requests: write  # the plan comment
jobs:
  infra:
    uses: SynthetiqAI/infra-workflow/.github/workflows/plan-apply.yml@v1
    secrets:
      SYNTHETIQ_NPM_KEY: ${{ secrets.SYNTHETIQ_NPM_KEY }}
```

The AWS account and the Synthetiq organization come from `_infra/github-ci.json`, which `configure.yml` writes:

```json
{ "aws_account_id": "111122223333", "organization_id": "<your-org-id>" }
```

The roles are the bootstrap stack's `synthetiq-infra-plan` and `synthetiq-infra-apply` in that account. To use other roles, pass `plan-role-arn`, `apply-role-arn` and `organization-id`; inputs win over the file.

## plan-apply.yml inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `plan-role-arn` | no | `synthetiq-infra-plan` in the file's account | AWS role for the plan (change-set verbs only) |
| `apply-role-arn` | no | `synthetiq-infra-apply` in the file's account | AWS role for the apply (full provisioning policy) |
| `organization-id` | no | the file's `organization_id` | Synthetiq org the apply provisions into |
| `aws-region` | no | `us-east-1` | Region for STS/role assumption |
| `oidc-audience` | no | `https://api.synthetiq.com` | Audience the Synthetiq trust verifies the GitHub token against |
| `synthetiq-login-url` | no | `https://login.synthetiq.com` | Synthetiq OAuth base URL |
| `node-version` | no | `22` | Node version |
| `working-directory` | no | `.` | Path to the infra root (holds `package.json`, `.npmrc`, `_infra/`) |

## configure.yml

```yaml
name: Configure Synthetiq
on:
  workflow_dispatch:
    inputs:
      aws-account-id:  { description: AWS account id the bootstrap stack is in, required: true }
      organization-id: { description: Synthetiq organization id (Console › Settings), required: true }
      setup-code:      { description: Setup code from Synthetiq Console's BYOI setup (optional), required: false }
permissions:
  id-token: write   # OIDC for the plan role
  contents: write   # push the config branch
jobs:
  configure:
    uses: SynthetiqAI/infra-workflow/.github/workflows/configure.yml@v1
    with:
      aws-account-id:  ${{ inputs.aws-account-id }}
      organization-id: ${{ inputs.organization-id }}
      setup-code:      ${{ inputs.setup-code }}
    secrets:
      SYNTHETIQ_NPM_KEY: ${{ secrets.SYNTHETIQ_NPM_KEY }}
```

It runs in the `synthetiq-configure` environment, which the bootstrap stack's plan role trusts; GitHub creates the environment on the first run. It:

1. Refuses if `SYNTHETIQ_NPM_KEY` is missing, or if `_infra/synthetiq.yaml` or the config branch already exists.
2. Assumes `synthetiq-infra-plan` and reads the bootstrap stack, which must be `CREATE_COMPLETE` or `UPDATE_COMPLETE`.
3. Checks the npm registry accepts `SYNTHETIQ_NPM_KEY`, runs `npm install`, then the stack's `InitCommand` with the plan role, and writes `_infra/github-ci.json`.
4. Commits `_infra/synthetiq.yaml`, `_infra/github-ci.json` and `package-lock.json` to `synthetiq-config` and pushes it.
5. Puts the next steps in the job summary: the Synthetiq trust policy to create, with its exact subject, and a link to open the pull request.

It pushes a branch rather than opening the pull request because a pull request opened with the workflow's token doesn't start the plan.

With a `setup-code` from Synthetiq Console's BYOI setup, it also reports its progress there, so Console can show each step:

- **When it starts:** a GitHub OIDC token for the audience `synthetiq-byoi-setup`. Synthetiq checks the token comes from the repo the setup names, then sets the setup's trust policy to the subject this repo sends.
- **The npm key:** whether the registry accepted it.
- **The branch:** the pushed branch and the link to open its pull request.
- **A failure:** the step that failed, with a link to the run.

Reports are best effort: one that can't be sent is logged as a warning and never fails the run. The code is masked in the log.

| Input | Required | Default | Description |
|---|---|---|---|
| `aws-account-id` | yes | — | AWS account the bootstrap stack is in |
| `organization-id` | yes | — | Synthetiq org to provision into |
| `stack-name` | no | `synthetiq-bootstrap` | Bootstrap stack name |
| `region` | no | `us-east-1` | Region the bootstrap stack is in |
| `branch` | no | `synthetiq-config` | Branch to push the config to |
| `node-version` | no | `22` | Node version |
| `working-directory` | no | `.` | Path to the infra root |
| `console-url` | no | `https://console.synthetiq.com` | Synthetiq Console, linked from the job summary |
| `setup-code` | no | — | Setup code from Synthetiq Console's BYOI setup; this run reports its progress there |
| `api-url` | no | `https://www.synthetiq.com/api` | Synthetiq API the setup code reports to |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `SYNTHETIQ_NPM_KEY` | yes | Auth for the Synthetiq private npm registry, to install `@synthetiq/cli`. |

## Caller prerequisites

- `package.json` pinning `@synthetiq/cli` and an `.npmrc` for the private registry (the template provides both).
- Two AWS roles trusting GitHub OIDC for the caller repo — `plan` on `…:pull_request` (and `…:environment:synthetiq-configure` for `configure.yml`), `apply` on `…:ref:refs/heads/main` — with policies from `synthetiq infra permissions --stage generate|provision`. The bootstrap stack creates both.
- A Synthetiq service account + OIDC trust on `repo:<owner>/<repo>:ref:refs/heads/main`.

The OIDC subject is always the **caller** repo, so trusts key off the consumer repo — this shared workflow never widens anyone's access.

## Versioning

Consumers pin a tag in `uses: …@v1`. This repo keeps two kinds of tags:

- **`vX.Y.Z`** — immutable releases (e.g. `v1.0.0`). Pin here for zero surprises.
- **`v1`** — a floating major alias that always points at the latest `v1.x.y`. The
  docs/template pin this so consumers pick up fixes without editing their wrapper.

### Releasing

```bash
# from a clean main with the change committed:
git tag -a v1.0.1 -m "v1.0.1: <summary>"   # immutable release
git push origin v1.0.1
git tag -f v1 v1.0.1^{}                     # move the floating major alias
git push -f origin v1
```

Bump the major (`v2`, and a new `v2.0.0`) only for breaking changes to the
inputs/secrets contract; leave `v1` in place so existing callers keep working.
