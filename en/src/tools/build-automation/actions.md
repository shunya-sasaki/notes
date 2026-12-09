# Actions

![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&labelColor=gray&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?logo=gitlab&labelColor=gray&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?logo=gitea&labelColor=gray&logoColor=white)

A lightweight guide to CI/CD automation across **GitHub Actions**,
**Gitea Actions**, and **GitLab CI/CD** (often casually referred to as
"GitLab Actions"), along with their key differences.

<!-- toc -->

- [📖 What is Actions?](#-what-is-actions)
  - [Workflow](#workflow)
  - [Event](#event)
  - [Job](#job)
  - [Step](#step)
  - [Action](#action)
  - [Runner](#runner)
- [⚖️ Differences Between GitHub, Gitea, and GitLab](#-differences-between-github-gitea-and-gitlab)
  - [Comparison table](#comparison-table)
  - [GitHub Actions vs. Gitea Actions](#github-actions-vs-gitea-actions)
  - [Why GitLab CI/CD is different](#why-gitlab-cicd-is-different)
- [🚀 How to Use Actions](#-how-to-use-actions)
  - [Register runner](#register-runner)
  - [Workflow files](#workflow-files)
  - [Register Actions Variables and Secrets](#register-actions-variables-and-secrets)

<!-- /toc -->

👉 [GitHub Actions Docs](https://docs.github.com/en/actions) /
[Gitea Actions Docs](https://docs.gitea.com/usage/actions/overview) /
[GitLab CI/CD Docs](https://docs.gitlab.com/ci/)

## 📖 What is Actions?

"Actions" (or CI/CD pipelines) is an event-driven automation platform built into
Git hosting services. It lets you automatically build, test, lint, package, and
deploy code whenever repository events happen (such as a push, pull/merge
request, tag, or schedule).

> [!NOTE]
> GitHub and Gitea use the name **Actions** and share nearly identical concepts
> and YAML syntax. GitLab calls its system **GitLab CI/CD** and organizes
> automation around **pipelines** and **stages** instead.

### Workflow

A **workflow** is an automated process defined in a YAML file in your
repository. It declares when the automation runs and which jobs it executes.

- **GitHub / Gitea**: One or more YAML files under `.github/workflows/` (or
  `.gitea/workflows/`).
- **GitLab**: Called a **pipeline**, defined in a single `.gitlab-ci.yml` file
  at the repository root (which can pull in other files via `include:`).

### Event

An **event** is a trigger that starts a workflow, such as `push`,
`pull_request`, `workflow_dispatch` (manual run), or `schedule` (cron).

- **GitHub / Gitea**: Declared at the top level with `on:`.
- **GitLab**: Pipelines run automatically on pushes, tags, and merge requests;
  fine-grained conditions are controlled with `workflow:rules:` and per-job
  `rules:`.

### Job

A **job** is a unit of work that runs on a single runner environment (a VM or
container). Jobs run independently and do not share filesystem state unless you
explicitly pass artifacts or caches.

- **GitHub / Gitea**: Jobs run in parallel by default; use `needs:` to enforce
  ordering.
- **GitLab**: Jobs are grouped into ordered **stages** (`build`, `test`,
  `deploy`). Jobs in the same stage run in parallel, and the next stage starts
  after the previous one succeeds (or use `needs:` for DAG execution).

### Step

A **step** is an individual task executed sequentially inside a job, sharing the
same runner workspace and environment. A step either runs a shell command
(`run:`) or invokes a reusable action (`uses:`).

- **GitHub / Gitea**: Listed under `steps:` inside each job.
- **GitLab**: No separate `steps:` block; a job runs shell commands listed in
  `before_script:`, `script:`, and `after_script:`.

### Action

An **action** is a packaged, reusable unit of work (such as checking out the
repository or setting up Node.js/Python) referenced by `uses: owner/repo@ref`.

- **GitHub / Gitea**: Installed from a Git repository or Marketplace and invoked
  inside `steps:`.
- **GitLab**: Uses container images (`image:`) directly for toolchains, checks
  out the repository automatically, and reuses YAML logic through `include:`,
  `extends:`, and **CI/CD Components**.

### Runner

A **runner** is the worker machine (hosted or self-hosted) that polls the Git
server, picks up queued jobs, executes them, and streams logs and status back.

- **GitHub**: GitHub-hosted runners (`ubuntu-latest`, `macos-latest`,
  `windows-latest`) or self-hosted `actions/runner`.
- **Gitea**: Self-hosted `act_runner` (based on `nektos/act`).
- **GitLab**: GitLab-hosted runners (on GitLab.com) or self-hosted
  `gitlab-runner` with pluggable executors (`docker`, `shell`, `kubernetes`,
  etc.).

## ⚖️ Differences Between GitHub, Gitea, and GitLab

### Comparison table

| Feature             | GitHub Actions                            | Gitea Actions                                 | GitLab CI/CD                                   |
| ------------------- | ----------------------------------------- | --------------------------------------------- | ---------------------------------------------- |
| **Config path**     | `.github/workflows/*.yml`                 | `.gitea/workflows/*.yml` (or `.github/...`)   | `.gitlab-ci.yml` (repo root)                   |
| **Multiple files**  | Yes (one file per workflow)               | Yes (one file per workflow)                   | Single entry file + `include:`                 |
| **Trigger syntax**  | `on: [push, pull_request]`                | `on: [push, pull_request]`                    | `workflow:rules:` / job `rules:`               |
| **Execution order** | Parallel jobs; `needs:` for order         | Parallel jobs; `needs:` for order             | Sequential `stages:`; `needs:` for DAG         |
| **Job commands**    | `steps:` (`run:` / `uses:`)               | `steps:` (`run:` / `uses:`)                   | `before_script:` / `script:` / `after_script:` |
| **Repo checkout**   | Explicit (`actions/checkout`)             | Explicit (`actions/checkout`)                 | Automatic by default                           |
| **Runtime model**   | VM-first (`runs-on:`), optional container | Container-first via `act_runner` labels       | Container-first (`image:` + `services:`)       |
| **Reusable units**  | Marketplace Actions, `workflow_call`      | GitHub-compatible Actions, `workflow_call`    | `include:`, `extends:`, CI/CD Components       |
| **Hosted runners**  | Built-in on GitHub.com                    | None by default (bring your own `act_runner`) | Built-in on GitLab.com                         |
| **Vars & Secrets**  | Separate (`vars.*` / `secrets.*`)         | Separate (`vars.*` / `secrets.*`)             | Unified CI/CD variables (Masked / Protected)   |
| **Expr syntax**     | `${{ secrets.TOKEN }}`                    | `${{ secrets.TOKEN }}`                        | Shell env vars (`$TOKEN`, `$CI_COMMIT_SHA`)    |
| **Default token**   | `${{ secrets.GITHUB_TOKEN }}`             | `${{ secrets.GITEA_TOKEN }}` / `GITHUB_TOKEN` | `$CI_JOB_TOKEN`                                |

### GitHub Actions vs. Gitea Actions

Gitea Actions was designed specifically to be **compatible with GitHub Actions**
using `act_runner` (built on `nektos/act`), so most workflow files transfer
between the two with little or no change. The main practical differences are:

- **Self-hosted by default**: Gitea has no built-in cloud runners; you must
  deploy and register at least one `act_runner`.
- **Container-based execution**: GitHub-hosted runners boot fresh VMs with many
  pre-installed tools. Gitea's `act_runner` typically runs jobs inside Docker
  containers mapped from runner labels, so images may be slimmer and require
  installing extra packages.
- **Workflow directory & action source**: Gitea reads `.gitea/workflows/` as
  well as `.github/workflows/`. Short action names like `actions/checkout@v4`
  resolve against the server's `DEFAULT_ACTIONS_URL` setting (often `gitea.com`
  or `github.com`), though full URLs also work.
- **Feature parity**: Core syntax (`on`, `jobs`, `steps`, `matrix`, `needs`,
  `secrets`, `vars`, artifacts, caches) works similarly, while some newer or
  GitHub-platform-specific features (e.g., certain event types, GitHub
  Environments/OIDC nuances, or Marketplace-only integrations) may behave
  differently or be unsupported.

### Why GitLab CI/CD is different

GitLab CI/CD predates GitHub Actions and follows a distinct design philosophy:

- **Single pipeline definition**: Instead of many independent workflow files, a
  project has one `.gitlab-ci.yml` that defines the entire pipeline graph
  (modularized with `include:` when it grows).
- **Stage-based by default**: Jobs belong to `stages:` that run sequentially
  unless you opt into a DAG with `needs:`.
- **Container-native, no action marketplace**: Rather than calling
  `actions/checkout` and `actions/setup-node` steps, GitLab automatically clones
  the repo and runs each job inside a Docker `image:` (e.g., `node:22`) with
  optional sidecar `services:` (such as `postgres:16`).
- **Environment variables over expressions**: GitLab injects dozens of
  predefined `$CI_*` variables and your custom CI/CD variables directly as shell
  environment variables instead of using `${{ ... }}` template expressions.
- **Unified Variables (no separate Secrets UI)**: Secrets are standard CI/CD
  variables flagged as **Masked** (hidden from logs), **Hidden** (unreadable in
  UI after creation), and/or **Protected** (only exposed on protected branches
  and tags).

## 🚀 How to Use Actions

### Register runner

#### GitHub Actions

GitHub-hosted runners (`ubuntu-latest`, `macos-latest`, `windows-latest`) work
out of the box with no setup. To add a **self-hosted runner**:

1. Open **Repository (or Org) → Settings → Actions → Runners → New self-hosted
   runner**.
2. Download and unpack the runner package shown on the page.
3. Configure and start it:

```sh
./config.sh --url https://github.com/<owner>/<repo> --token <REGISTRATION_TOKEN>
./run.sh
```

To run it as a background service on Linux/macOS:

```sh
sudo ./svc.sh install
sudo ./svc.sh start
```

#### Gitea Actions

1. Ensure Actions is enabled in Gitea's `app.ini` (`[actions] ENABLED = true`)
   and in **Repository → Settings → Units → Enable Repository Actions**.
2. Get a registration token from **Site Administration → Actions → Runners**
   (global), **Organization → Settings → Actions → Runners**, or **Repository →
   Settings → Actions → Runners**.
3. Register and run `act_runner` (binary or Docker):

```sh
act_runner register \
  --instance https://gitea.example.com \
  --token <REGISTRATION_TOKEN> \
  --name my-runner \
  --labels ubuntu-latest:docker://docker.gitea.com/runner-images:ubuntu-latest

act_runner daemon
```

> [!TIP]
> The label prefix before `:` (e.g., `ubuntu-latest`) is the exact value you
> reference in `runs-on:` inside your workflow file.

#### GitLab CI/CD

GitLab.com provides hosted runners by default. To register a **self-hosted
runner**:

1. Open **Project (or Group / Admin) → Settings → CI/CD → Runners → New project
   runner**, set tags, and copy the generated authentication token (`glrt-...`).
2. Install `gitlab-runner`, register it, and start the service:

```sh
gitlab-runner register \
  --url https://gitlab.com \
  --token <RUNNER_AUTH_TOKEN> \
  --executor docker \
  --docker-image alpine:latest

gitlab-runner run
```

### Workflow files

Below is the same minimal CI workflow (install dependencies and run tests on
push and pull/merge requests) written for each platform.

#### GitHub Actions

_.github/workflows/ci.yml_:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

#### Gitea Actions

_.gitea/workflows/ci.yml_ (`.github/workflows/ci.yml` is also recognized):

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest # Must match a label registered on act_runner
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

#### GitLab CI/CD

_.gitlab-ci.yml_:

```yaml
stages:
  - test

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

test:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm test
```

Notice that GitLab needs neither a checkout step nor a Node setup action: the
repository is cloned automatically and the job runs directly inside the
`node:22` container.

### Register Actions Variables and Secrets

Use **variables** for non-sensitive configuration (URLs, feature flags, build
targets) and **secrets** for credentials (API keys, deploy tokens, SSH keys).

#### GitHub Actions

- **Where to set**: **Settings → Secrets and variables → Actions** (available at
  Organization, Repository, and Environment scope).
- **Secrets** are encrypted, never readable again in the UI, and automatically
  masked in logs.

```yaml
steps:
  - name: Deploy
    env:
      DEPLOY_ENV: ${{ vars.DEPLOY_ENV }}
      API_KEY: ${{ secrets.API_KEY }}
    run: ./deploy.sh
```

#### Gitea Actions

- **Where to set**: **Settings → Actions → Secrets** and **Settings → Actions →
  Variables** (available at Global/User, Organization, and Repository scope).
- Uses the exact same `${{ vars.* }}` and `${{ secrets.* }}` syntax as GitHub
  Actions:

```yaml
steps:
  - name: Deploy
    env:
      DEPLOY_ENV: ${{ vars.DEPLOY_ENV }}
      API_KEY: ${{ secrets.API_KEY }}
    run: ./deploy.sh
```

#### GitLab CI/CD

- **Where to set**: **Settings → CI/CD → Variables** (available at Instance,
  Group, and Project scope).
- GitLab combines variables and secrets into one list. For sensitive values,
  enable:
  - **Masked** (or **Masked and hidden**) to redact the value in job logs.
  - **Protected** to expose the variable only on protected branches and tags.
  - **Environment scope** (optional) to restrict the variable to specific
    environments (e.g., `production`).
- All configured variables are automatically injected into the job shell:

```yaml
deploy:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Deploying to $DEPLOY_ENV"
    - ./deploy.sh # Reads $API_KEY directly from the environment
```
