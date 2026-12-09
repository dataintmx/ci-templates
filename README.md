# ci-templates

Reusable GitHub Actions workflows (`on: workflow_call`) for DataInt repos. All run with `contents: read`.

## python-ci

```yaml
jobs:
  ci:
    uses: dataintmx/ci-templates/.github/workflows/python-ci.yml@v1
    with:
      python-version: "3.13"
      services: postgres,redis
      postgres-image: postgis/postgis:15-3.4
      postgres-extra-dbs: "app_test,audit_test"
      pre-test-command: bash tests/fixtures/db/load.sh
      test-path: tests
      cov-min: 70
      mypy-path: src/configs
      test-env: |
        APP_ENV=test
        FEATURE_X=1
      extra-packages: "pytest-asyncio httpx"
      lint-blocking: false
      comment-pr: true
```

- `postgres-image` (string, default `postgres:16`): image of the ephemeral Postgres; use `postgis/postgis:15-3.4` for PostGIS repos.
- `postgres-extra-dbs` (string, default `""`): comma-separated extra databases created with `createdb` once Postgres is healthy. Each name must match `^[a-z0-9_]+$`.
- `pre-test-command` (string, default `""`): shell command run from the repo root right before pytest, with `test-env` already exported (e.g. `bash tests/fixtures/db/load.sh`). Passed via an environment variable and run with `bash -c`.
- `test-env` (string, default `""`): lines `CLAVE=valor` with non-secret test values, written to `$GITHUB_ENV` before the tests. Each line must match `CLAVE=valor` with `CLAVE` in `[A-Z0-9_]`; empty lines are ignored.
- `extra-packages` (string, default `""`): extra pip packages for the tests, space-separated, installed with `pip install`.
- `lint-blocking` (boolean, default `true`): when `false`, ruff and mypy run with `continue-on-error` (informational mode).
- `comment-pr` (boolean, default `false`): on same-repo `pull_request` events, creates or updates (marker `<!-- python-ci-report -->`) a PR comment with the test and coverage report. If the token lacks permission (forks, Dependabot) the step only emits a notice and does not fail the job.

Every run writes a test/coverage table (from `junit.xml` and `coverage.xml`, plus up to 10 failed tests) to the job summary. The caller must grant `pull-requests: write`, since a called workflow cannot exceed the caller's permissions:

```yaml
permissions:
  contents: read
  pull-requests: write

jobs:
  ci:
    uses: dataintmx/ci-templates/.github/workflows/python-ci.yml@v1
    with:
      comment-pr: true
```

Runs `poetry check --lock`, `poetry install --sync --only main`, ruff check/format, mypy (only with config or `mypy-path`) and pytest with coverage. Fails if the repo contains `poetry update`. Uploads `coverage.xml` and `junit.xml` as `python-ci-reports`. Services are exposed as `POSTGRES_URL` and `REDIS_URL`.

## node-ci

```yaml
jobs:
  ci:
    uses: dataintmx/ci-templates/.github/workflows/node-ci.yml@v1
    with:
      package-manager: bun
      node-version: "22"
```

## docker-build

```yaml
jobs:
  build:
    uses: dataintmx/ci-templates/.github/workflows/docker-build.yml@v1
    with:
      dockerfile: Dockerfile
      image: dataintmx/authservice
      tag-prefix: ${{ github.ref_name == 'main' && 'prod' || 'qa' }}
      smoke-cmd: python -c "import src.asgi"
      push: ${{ github.event_name == 'push' }}
    secrets:
      DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
      DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
```

Output `tag` is `<tag-prefix>_<sha7>`.

## k8s-deploy

```yaml
jobs:
  deploy:
    needs: build
    uses: dataintmx/ci-templates/.github/workflows/k8s-deploy.yml@v1
    with:
      cluster: dataint-services-qa
      namespace: authservice
      deployment: authservice
      container: authservice
      image: dataintmx/authservice:${{ needs.build.outputs.tag }}
    secrets:
      DIGITALOCEAN_ACCESS_TOKEN: ${{ secrets.DIGITALOCEAN_ACCESS_TOKEN }}
```

With `use-openbao: true` and `openbao-url`, credentials come from OpenBao via GitHub OIDC (the caller must grant `id-token: write`). On a failed rollout or unready/restarting pods the deployment is rolled back and the job fails.

## ci-metrics

```yaml
jobs:
  metrics:
    needs: ci
    if: always()
    uses: dataintmx/ci-templates/.github/workflows/ci-metrics.yml@v1
    with:
      lint-result: ${{ needs.ci.result }}
```
