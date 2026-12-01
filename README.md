# ReqGuard — QA Automation / SDET Portfolio

ReqGuard demonstrates verification across system boundaries: submit a requirement
in a browser, receive an authored analysis, and trace the response to a committed
database row by `run_id`. The product uses a **deterministic fake provider** with
no live model calls. The separate offline AI Quality component verifies evaluation
mechanics; its passing tests do **not** prove live-model semantic quality.

Inspect the [requirements, risks and accepted test evidence](docs/portfolio/TRACEABILITY_MATRIX.md) or the [execution evidence index](docs/portfolio/EVIDENCE_INDEX.md) for source-bound historical CI results and platform/release limitations.

---

## Tech Stack

- Python and FastAPI / Pydantic for the product API
- PostgreSQL and Psycopg for persistence
- HTML, CSS and JavaScript modules for the UI
- TypeScript and Playwright for Chromium / HTTP / SQL checks
- Node.js for frontend DOM-adapter contract tests
- pytest for Python contracts and offline evaluation
- Docker Compose for the documented service setup
- GitHub Actions for hosted automation

---

## Architecture and published behavior

```text
Browser: HTML / CSS / JavaScript modules
  │ same-origin POST /analyses {requirement_text}
  ▼
FastAPI / Pydantic (Python 3.12)
  │ validate → authored fake result → parameterized INSERT + acknowledged COMMIT
  ▼
PostgreSQL 17.11: public.analyses
  └─ run_id, provider, status, original_input, analysis_payload JSONB, created_at

GitHub Actions verifies the path:
  Chromium / Playwright (TypeScript) → real FastAPI → independent pg SQL connection

Separate offline path (Python 3.13.1):
  synthetic dataset → hard-fail rules / metrics / evidence integrity / fake execution
```

| Boundary | Implementation and contract |
| --- | --- |
| UI | [Local page](reqguard/static/index.html), [request/rendering logic](reqguard/static/app.mjs). No frontend build or CDN; JavaScript required. Loading disables duplicate submission; API text uses text nodes. |
| API | [Routes and fixture](reqguard/main.py): `GET /`, static assets, `POST /analyses`; [OpenAPI](http://127.0.0.1:8000/openapi.json) when running. Strict string, 1–2000 characters, with non-whitespace content; original input is preserved. Invalid requests return 422 before provider/persistence. |
| Persistence | [Repository](reqguard/persistence.py), [schema](db/001_init.sql). HTTP 200 follows acknowledged COMMIT; each result has a new UUID. `created_at` is the database transaction-start timestamp. |
| Failures | Missing `DATABASE_URL` or connection/INSERT/COMMIT failure returns 503 with `Persistence unavailable`; no automatic retry. An uncertain COMMIT acknowledgement or network failure can leave a row despite no success response. Unexpected application errors retain HTTP 500 semantics. |

Only the exact text `The user can quickly reset their password` returns
`provider: fake`, `status: completed` and analysis identifying `quickly`, missing
measurable duration criteria, and a candidate password-reset test. Other valid
text returns `unsupported_fixture` and `analysis: null`. Both outcomes persist;
unsupported payloads use **SQL NULL**, not JSON literal `null`. Constraints enforce
status/payload consistency. A candidate test is authored output, not an executed
password-reset test.

---

## QA Automation Coverage

### Browser, HTTP and PostgreSQL

The [Chromium scenarios](quality/browser/analyses.spec.ts) cover:

- the supported requirement: visible completed result and an independently read committed SQL row;
- invalid whitespace: an actual HTTP 422 response and unchanged SQL data;
- other valid input: visible `unsupported_fixture` result and SQL NULL analysis;
- response / row correlation by `run_id`, preserved input, sentinel checks and owned cleanup receipts.

The provider is deterministic and the authored test scenario is output, not an
executed password-reset feature. Coverage is Chromium only; Firefox and WebKit
results are not claimed.

### Frontend and Python Contracts

- [Frontend contracts](tests/ui.test.mjs) check loading, stale state, readable validation errors, uncertain network outcomes, no automatic retries and text-node rendering.
- These DOM-adapter checks are separate from real-browser E2E.
- [API contracts](tests/test_analyses.py), [persistence unit tests](tests/test_persistence_unit.py) and [UI HTTP tests](tests/test_ui.py) provide additional Python test coverage. Source presence does not prove a fresh execution of every suite.
- [Real-DB tests](tests/test_postgres_integration.py) and the [network/SQL smoke](scripts/rg04_network_sql_smoke.py) are separate procedures. The ownership limits for standalone DB, Compose and smoke procedures are described under [Coverage and GitHub Actions evidence](#coverage-and-github-actions-evidence).

### Deterministic AI Quality

The separate offline evaluator tests synthetic dataset loading, hard-fail rules,
metrics, evidence integrity and fake execution. It does not measure the reasoning
or semantic quality of a live model. See [AI Quality: what is established](#ai-quality-what-is-established)
and the [evidence index](docs/portfolio/EVIDENCE_INDEX.md#p03).

---

## Quality Practices Demonstrated

- Requirements and risks mapped to identifiable tests and execution evidence
- Positive, invalid and unsupported-input scenarios with distinct assertions
- Real HTTP checks combined with independent committed-data verification
- Test-data ownership checks, sentinel preservation and targeted cleanup evidence
- Explicit separation of browser E2E, DOM contracts and Python unit seams
- Source-bound CI runs, receipt checksums and documented evidence custody
- Scoped privacy checks and honest handling of missing or inaccessible evidence

These practices do not establish complete RG-05 isolation, universal privacy
protection or production readiness.

---

## Actual Execution Evidence

### H — historical presentation base

Accepted post-merge GitHub Actions results on **2026-11-22**, all `push(main)`,
attempt 1, at **`9606662a5e7c895d792794a43bf349f1d426446c`**:

| Workflow | Execution | Recorded conclusion |
|---|---|---|
| Chromium → FastAPI → PostgreSQL | [RG-06D 45019571841](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45019571841) | completed / success |
| Frontend DOM-adapter contracts | [Frontend 45019571836](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45019571836) | completed / success |
| Deterministic offline evaluator | [Offline 45019571833](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45019571833) | completed / success |

### B — published documentation baseline

Accepted records E-R09-017/018 bind three successful `push(main)` runs and
five successful jobs, all attempt 1 on **2026-11-22**, to
**`76164a0e71357cd6dbe9188294f899c155cbdb34`**.

| Workflow | Execution | Recorded conclusion |
|---|---|---|
| Chromium → FastAPI → PostgreSQL | [RG-06D 45023788582](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45023788582) | completed / success |
| Frontend DOM-adapter contracts | [Frontend 45023788547](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45023788547) | completed / success |
| Deterministic offline evaluator | [Offline 45023788642](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45023788642) | completed / success |

Accepted run metadata and corroborated strict gates support those B results.
B primary receipt bytes remain `NOT_INSPECTED` in the accepted review.
Availability of archived B artifacts after expiry is `UNKNOWN`.

### P — separately retained execution receipts

For an evidence walkthrough, follow the [traceability matrix](docs/portfolio/TRACEABILITY_MATRIX.md)
to [P01 browser/HTTP/SQL receipts](docs/portfolio/EVIDENCE_INDEX.md#p01),
[P02 frontend JUnit](docs/portfolio/EVIDENCE_INDEX.md#p02) and
[P03 offline logs](docs/portfolio/EVIDENCE_INDEX.md#p03).
Those detailed accepted post-merge records retain their original
**`4640729a9662ef76922f6b22243edb41db65d486`** execution identities of 2026-11-21.
Historical D1 records retain their older revisions. Each evidence tier applies
to its own source revision.

Artifacts can expire or require GitHub authentication. The index identifies
owner-retained P originals and their custody. Known Playwright Git-metadata
sanitization has a scoped privacy acceptance. Raw pre-sanitization report bytes
remain unavailable. The qualified Windows R2.3 manual demo has its own source
and capture limitations. Hosted Ubuntu CI leaves literal reproduction of the
main Windows guide **BLOCKED**.

---

## Project Status

- `EMPLOYER_READINESS = READY_WITH_EXPLICIT_LIMITATIONS`
- `FORMAL_RELEASE = NOT_AUTHORIZED`

Suitable for a bounded **code-and-CI portfolio walkthrough**, with the evidence and
limitations above. This is not a fully released production system or a fresh
Windows runtime demonstration.

Existing restrictions remain:

- `RG05 = BLOCKED`
- `G05 = DEFERRED BY OWNER / NOT SATISFIED`
- `PRELAUNCH_DECISION = REFUSE`
- `STAGE_B = NOT_AUTHORIZED`
- `RELEASE = NOT_AUTHORIZED`
- `WINDOWS_README_LITERAL_REPRODUCTION = BLOCKED`
- `RUNTIME_SAFETY_D_TO_J = OPEN`
- `PUBLIC_REVIEW_RECORD = UNRESOLVED`

Linux CI and portfolio documentation do not satisfy these gates. The separate
qualified Windows demo does not verify literal reproduction of this guide.
The private Docker-config proposal is not adopted or implemented. Do not infer
permission to provision, launch, clean up resources or release the project.

---

## Repository Structure

```text
.github/workflows/          # Chromium, frontend and offline evaluator workflows
reqguard/                  # FastAPI product and Python evaluator
  static/                  # Browser UI
  evaluation/              # Deterministic offline evaluation
quality/browser/           # Playwright / independent PostgreSQL assertions
tests/                     # Python tests and frontend DOM contracts
db/001_init.sql            # PostgreSQL schema
scripts/                   # Source-bound verification / evidence harnesses
docs/portfolio/            # Requirements, risks and evidence navigation
docs/ai-quality/           # Offline evaluation contracts and historical evidence
compose.yaml               # Existing local service configuration
```

The diagram describes tracked content, not permission to run every procedure.
Local RG-05 orchestration and retained private evidence are not clone prerequisites;
see [published scope and historical evidence](#published-scope-local-rg-05-work-and-historical-evidence).

---

## Documentation Provenance

PR #9 merged the portfolio documentation represented by published baseline B
(`76164a0e71357cd6dbe9188294f899c155cbdb34`). `FORMAL_RELEASE = NOT_AUTHORIZED`.
On 2026-12-01, this documentation delta was statically reviewed before publication;
no CI or fresh runtime had been executed for it (`NOT_RUN`). Step 0 still requires
an independent public review record for the exact revision before execution can be considered.

**Documentation provenance (2026-11-01).** This guide was updated from accepted merge
[`ca03b640bfaa5c8691efda620e993ed5a38242db`](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/commit/ca03b640bfaa5c8691efda620e993ed5a38242db);
the revision containing this updated guide must be independently reviewed
and identified through the public revision record required in step 0.
The earlier RG-STATE-01 / 2026-10-27 guide described
[`3b04823484222c1063d3f58f428535198c8be10e`](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/commit/3b04823484222c1063d3f58f428535198c8be10e).
RG-README-02 was a pre-publication review label, not a setup dependency.
“Portfolio v1.0” labels the portfolio scope; application/package metadata remains
`0.1.0`. **Portfolio V1.0 is not yet declared released.** Use only the runtime
inputs and tracked README of the immutable revision admitted in step 0.

---

## Reproduce the browser-to-database demo

Commands use **Windows PowerShell 5.1 or PowerShell 7**, on Windows x64, from the
repository root unless stated otherwise. Prerequisites: Git 2.49 or later (for
`clone --revision` in step 0), uv, CPython 3.12,
Docker Desktop with a running local Linux engine and Compose, and a
JavaScript-enabled browser. Node is needed only for frontend tests or Playwright.
The Windows browser launcher enforces CPython 3.12 x64, Node **24.15.0**, npm
**11.12.1**, Compose **2.x or exactly 5.5.1**, and a local named-pipe Docker
context. It does not pin a Python patch, Git, uv or Docker Desktop version.
CI pins Python 3.12.10 and uv 0.11.22; those are CI references, not extra Windows
launcher gates. Offline evaluation requires separate Python **3.13.1**.
Setup can download locked packages and the PostgreSQL image. Credentials below
are synthetic local demo credentials.

**Windows execution status (2026-11-01): `WINDOWS_REPRODUCTION = NOT_EXECUTED`.**
The 2026-11-01 README correction used static verification. At that review, fresh
Windows setup, Docker/schema initialization, browser/HTTP/SQL verification,
product tests, smoke, E2E, shutdown and offline setup/execution were **NOT RUN**.
Historical local tests, hosted Linux CI and accepted Codespace manual evidence
leave this Windows procedure unverified.

**Open execution-safety dependencies: `RUNTIME_SAFETY_D_TO_J = OPEN`.**
`README_DOCUMENTATION_CORRECTED != WINDOWS_RUNTIME_VERIFIED`. Execution requires
independent disposition and explicit authorization. STOP if ownership or outcomes
are uncertain.
README-only changes do not repair these implementation/execution limitations:

- **D — Root Compose:** fixed project, volume and ports; absence before startup and
  matching names/labels do not establish creation ownership across a race.
- **E — Network/SQL smoke:** SQL target identity is not immutably bound to the HTTP
  database; cleanup can follow incomplete independent row-ownership verification.
- **F — PostgreSQL integration:** deletion by collected UUID lacks the stronger
  independent ownership revalidation contract.
- **G — Browser launcher:** resource inspection/use is not atomic; schema bind checks
  do not verify the exact host source path.
- **H — Image provenance:** local PostgreSQL uses a mutable tag; CI pins a digest.
- **I — Windows compatibility:** PowerShell argument behavior, Docker backend,
  Job Objects and NTFS-specific behavior still need witnessed Windows evidence.
- **J — Evidence:** private artifacts, integrity checks, retention and separate
  validation/copy/publication steps retain race boundaries; no atomicity is claimed.

### 0. Use a new checkout and verify the reviewed guide

Use `REVIEWED_REVISION = full 40-character Git commit SHA` from a specific,
publicly accessible release/review record that explicitly approves that exact
revision and its tracked reproduction guide. Record the URL, full SHA and review
decision. A moving branch, ordinary commit listing or PR is not automatically proof
of that approval. Inspect the record itself before confirming below; URL syntax
checks and an operator confirmation do not independently authenticate its contents.

**Public provenance status (2026-11-01): `PUBLIC_REVIEW_RECORD = UNRESOLVED`.**
No qualifying public record for a revision containing this correction has been
established. STOP before reproduction until one is available. The historical audit
baseline is not the unknown future commit containing an accepted corrected README.
Do not embed that future README's own commit SHA as a permanent expected literal.

The command below uses [Git's `clone --revision`](https://git-scm.com/docs/git-clone/2.49.0)
to select the supplied commit with detached HEAD, without a moving-main checkout
or local branch. Unsupported Git, unavailable revision or any command failure
means STOP; do not fall back to cloning the current branch tip.

Do not run fresh-user setup in the protected dirty working tree. Use a new
PowerShell session, trusted tools on PATH, and an absent destination under a
trusted user-private parent. Execute each block as a unit. Any exception means
STOP: do not paste subsequent blocks. Windows PowerShell does not turn every
native failure into a terminating error with `$ErrorActionPreference` alone.
The immediate `$LASTEXITCODE` checks below provide fail-stop behavior
([Microsoft reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1#lastexitcode)).

```powershell
$ErrorActionPreference = 'Stop'
function Assert-Native {
    if ($LASTEXITCODE -ne 0) { throw "Native command failed (exit $LASTEXITCODE); STOP" }
}
$port01ReviewRecord = Read-Host 'HTTPS URL of the public release/review record'
[uri]$port01ReviewUri = $null
if (-not [uri]::TryCreate($port01ReviewRecord, [UriKind]::Absolute, [ref]$port01ReviewUri) -or
    $port01ReviewUri.Scheme -ne 'https' -or $port01ReviewUri.UserInfo) {
    throw 'A public HTTPS review-record URL without credentials is required'
}
$REVIEWED_REVISION = Read-Host 'Full 40-character commit SHA explicitly approved in that record'
if ($REVIEWED_REVISION -notmatch '\A[0-9a-fA-F]{40}\z') {
    throw 'A complete reviewed commit SHA is required'
}
$REVIEWED_REVISION = $REVIEWED_REVISION.ToLowerInvariant()
if ((Read-Host 'Type REVIEWED after checking the record approves this SHA and its tracked guide') -cne 'REVIEWED') {
    throw 'Public revision provenance is unconfirmed; STOP'
}
$port01Target = Read-Host 'Absolute NEW checkout directory (must not exist)'
if (-not [IO.Path]::IsPathRooted($port01Target) -or (Test-Path -LiteralPath $port01Target)) {
    throw 'An absolute absent destination is required'
}
git clone "--revision=$REVIEWED_REVISION" --no-tags https://github.com/Yeromenko-Kateryna/reqguard-quality-platform.git $port01Target
Assert-Native
Set-Location -LiteralPath $port01Target
$port01Repo = (Get-Location).Path
$port01Head = git rev-parse HEAD
Assert-Native
if ($port01Head -ne $REVIEWED_REVISION) {
    throw 'Checkout differs from the reviewed immutable revision; STOP'
}
$port01InitialStatus = @(git status --porcelain=v1 -uall)
Assert-Native
if ($port01InitialStatus.Count) { throw 'New checkout is not clean' }
Get-FileHash -LiteralPath README.md -Algorithm SHA256
```

Use the README tracked in this admitted revision directly. Do not replace it or
copy protected/untracked files from the original working tree. The clean-checkout
check includes README; any unexpected change means STOP. Record its file hash as
evidence of the working copy, not as a substitute for reviewed revision provenance.
Windows checkout line endings can differ from repository blob bytes; record which
representation a digest describes. No private README artifact or hash handoff is
an active setup dependency.

### 1. Preflight environment/resources, then install the product

The root [Compose file](compose.yaml) retains historical names: project
`reqguard_rg04_v11`, volume `reqguard_rg04_v11_pgdata_20261008`, host port 55432.
It does not create a random isolated database. Admit only an initially absent
project/network/volume. A matching name or label does not prove ownership or make
data disposable. On collision or inspection failure STOP without adoption, restart,
schema writes or deletion; ownership resolution is separate. Do not run concurrent
creators against these fixed names. Explicit project/file/context arguments follow
[Docker's project-name precedence](https://docs.docker.com/compose/how-tos/project-name/).
The smoke uses bare Compose internally, so it also needs the same repository root,
selected context and no ambient Compose overrides.

```powershell
$port01Overrides = @(Get-ChildItem Env: | Where-Object {
    $_.Name -match '^(COMPOSE_|DOCKER_|PG|PYTHON|PYTEST_|UV_|NODE_|NPM_CONFIG_|PW_TEST_|RG06)' -or
    $_.Name -in @('DATABASE_URL', 'VIRTUAL_ENV') -or
    ($_.Name -like 'PLAYWRIGHT_*' -and $_.Name -ne 'PLAYWRIGHT_BROWSERS_PATH')
} | Select-Object -ExpandProperty Name)
if ($port01Overrides.Count) {
    throw ('Review unexpected environment variable NAMES only: ' + ($port01Overrides -join ', '))
}
foreach ($port01File in @('.env', 'compose.override.yaml', 'compose.override.yml',
    'docker-compose.override.yaml', 'docker-compose.override.yml', '.npmrc', 'quality/browser/.npmrc')) {
    if (Test-Path -LiteralPath $port01File) { throw "Unexpected local configuration: $port01File" }
}
# Review uv/npm user/global configuration locally; do not print tokens or values.
$port01Context = docker context show
Assert-Native
$port01Endpoint = docker context inspect $port01Context --format '{{.Endpoints.docker.Host}}'
Assert-Native
if ($port01Endpoint -notlike 'npipe://*') { throw 'Local named-pipe Docker context required' }
Write-Output "Selected Docker context: $port01Context"
if ((Read-Host 'Type selected context name to confirm intended local engine') -cne $port01Context) {
    throw 'Context unconfirmed'
}
$env:DOCKER_CONTEXT = $port01Context
$port01Engine = docker --context $port01Context info --format '{{.OSType}}'
Assert-Native
if ($port01Engine -ne 'linux') { throw 'Linux engine required' }
docker --context $port01Context version
Assert-Native
$port01ComposeVersion = docker --context $port01Context compose version --short
Assert-Native
$port01ComposeVersion = $port01ComposeVersion.TrimStart('v')
if (-not ($port01ComposeVersion.StartsWith('2.') -or $port01ComposeVersion -eq '5.5.1')) {
    throw 'Compose 2.x or exactly 5.5.1 required for Windows browser launcher'
}
$port01Project = 'reqguard_rg04_v11'
$port01Volume = 'reqguard_rg04_v11_pgdata_20261008'
$port01Compose = @('--context', $port01Context, 'compose', '--project-directory', $port01Repo,
    '-f', (Join-Path $port01Repo 'compose.yaml'), '-p', $port01Project)
$port01ConfigJson = docker @port01Compose config --format json
Assert-Native
$port01Config = $port01ConfigJson | ConvertFrom-Json
if ($port01Config.name -ne $port01Project -or
    $port01Config.volumes.rg04_pgdata.name -ne $port01Volume -or
    $port01Config.services.db.image -ne 'postgres:17.11-bookworm') { throw 'Compose identity mismatch' }
$port01Containers = @(docker --context $port01Context ps -a --format '{{.ID}}|{{.Names}}|{{.Labels}}|{{.Ports}}')
Assert-Native
$port01Networks = @(docker --context $port01Context network ls --format '{{.ID}}|{{.Name}}|{{.Labels}}')
Assert-Native
$port01Volumes = @(docker --context $port01Context volume ls --format '{{.Name}}|{{.Labels}}')
Assert-Native
$port01Conflicts = @($port01Containers + $port01Networks + $port01Volumes | Where-Object {
    $_ -match 'reqguard_rg04_v11|55432|8000'
})
if ($port01Conflicts.Count) {
    $port01Conflicts | Write-Output
    throw 'Existing potentially conflicting Docker resources; ownership review required'
}
foreach ($port01Port in @(55432, 8000)) {
    $port01Probe = [Net.Sockets.TcpListener]::new([Net.IPAddress]::Any, $port01Port)
    $port01Probe.Server.ExclusiveAddressUse = $true
    try { $port01Probe.Start() } finally { $port01Probe.Stop() }
}
docker @port01Compose config -q
Assert-Native

$port01Venv = Join-Path $env:TEMP ('reqguard-port01-' + [guid]::NewGuid().ToString('N'))
if (Test-Path -LiteralPath $port01Venv) { throw 'Environment already exists' }
$env:UV_PROJECT_ENVIRONMENT = $port01Venv
uv lock --check
Assert-Native
uv sync --locked --python 3.12
Assert-Native
uv run --locked --no-sync python -c "import sys, struct, tomllib, importlib.metadata as m; assert sys.platform == 'win32' and sys.implementation.name == 'cpython' and sys.version_info[:2] == (3,12) and struct.calcsize('P') == 8; lock=tomllib.load(open('uv.lock','rb')); pins={p['name']:p['version'] for p in lock['package']}; names=('fastapi','uvicorn','psycopg','psycopg-binary','pytest','httpx'); assert all(m.version(n)==pins[n] for n in names); print(sys.version); print({n:m.version(n) for n in names})"
Assert-Native
```

This conservative reproduction gate is not a claim that every rejected variable
is a launcher security gate. Do not silently unset unknown overrides. Review them
without exposing values, then start a clean session. Review trusted executable
paths and uv/npm user/global configuration locally; stop on unexplained package
sources or execution settings. Port checks are point-in-time probes, not reservations.
Repeat the resource/port checks immediately before startup after installation.
A race, failed or uncertain startup means STOP; never connect to a replacement
service. Keep `UV_PROJECT_ENVIRONMENT` set for product commands; no existing
project `.venv` is needed. Record its absolute path privately.

### 2. Start new PostgreSQL, initialize schema, start FastAPI

```powershell
docker @port01Compose up --wait --wait-timeout 90 db
Assert-Native
$port01DbId = docker @port01Compose ps -q db
Assert-Native
if (-not $port01DbId -or @($port01DbId).Count -ne 1) { throw 'Expected one new DB container' }
$port01DbLabelsJson = docker --context $port01Context inspect --format '{{json .Config.Labels}}' $port01DbId
Assert-Native
$port01DbLabels = $port01DbLabelsJson | ConvertFrom-Json
if ($port01DbLabels.'com.docker.compose.project' -ne $port01Project -or
    $port01DbLabels.'com.docker.compose.service' -ne 'db') { throw 'Resource identity mismatch' }
docker --context $port01Context inspect --format '{{json .Mounts}} {{json .NetworkSettings.Ports}} {{json .NetworkSettings.Networks}}' $port01DbId
Assert-Native
docker --context $port01Context volume inspect --format '{{.Name}} {{.CreatedAt}} {{json .Labels}}' $port01Volume
Assert-Native
docker --context $port01Context network inspect --format '{{.Id}} {{json .Labels}} {{json .Containers}}' reqguard_rg04_v11_default
Assert-Native
# Before writes, require exactly the recorded NEW container/volume/network, correct
# project/service labels, port 127.0.0.1:55432 -> 5432, and no other network members.
# Mounts must be this new volume at /var/lib/postgresql/data and the exact checkout
# db/001_init.sql at /schema/001_init.sql, read-only. No extra mounts are admitted.
# Volume labels: org.reqguard.scope=rg04-v1.1-local-test and
# org.reqguard.owner=reqguard-quality-platform. Save IDs/creation receipts privately.
if ((Read-Host 'Type OWNED after checking all resource fields above') -cne 'OWNED') { throw 'Ownership unconfirmed' }
docker @port01Compose exec -T db pg_isready -U reqguard -d reqguard
Assert-Native
docker @port01Compose exec -T db psql -X -v ON_ERROR_STOP=1 -U reqguard -d reqguard -c "SELECT current_database(), current_user, current_setting('server_version'), to_regclass('public.analyses');"
Assert-Native
# Require reqguard / reqguard / 17.11 and NULL table identity before schema writes.
if ((Read-Host 'Type NEW DB after verifying the four identity fields') -cne 'NEW DB') { throw 'DB identity unconfirmed' }
docker @port01Compose exec -T db psql -X -v ON_ERROR_STOP=1 -U reqguard -d reqguard -f /schema/001_init.sql
Assert-Native
docker @port01Compose exec -T db psql -X -v ON_ERROR_STOP=1 -U reqguard -d reqguard -c "SELECT column_name, data_type, is_nullable, column_default FROM information_schema.columns WHERE table_schema='public' AND table_name='analyses' ORDER BY ordinal_position; SELECT count(*) FROM public.analyses;"
Assert-Native
# Require all six columns to match db/001_init.sql (JSONB, TIMESTAMPTZ), count = 0.
if ((Read-Host 'Type SCHEMA after checking columns and empty table') -cne 'SCHEMA') { throw 'Schema unconfirmed' }
$env:DATABASE_URL = 'postgresql://reqguard:local_only_reqguard@127.0.0.1:55432/reqguard'
uv run --locked uvicorn reqguard.main:app --host 127.0.0.1 --port 8000
Assert-Native
```

Expected: healthy database, correct database/role/version/schema, Uvicorn listening
on loopback port 8000. The schema is mounted read-only; application is **manual**,
not an initialization hook. `CREATE TABLE IF NOT EXISTS` does not migrate/repair
schema drift. A failed/uncertain startup retains resources for ownership review.

### 3. Submit once and correlate UI, HTTP and read-only SQL

1. Open [the product page](http://127.0.0.1:8000/) and browser DevTools → Network.
2. Keep the exact fixture `The user can quickly reset their password`. Click
   **Submit requirement** once.
3. Expect one `POST /analyses`, HTTP **200**, UUID `run_id`, `fake`, `completed`,
   ambiguity `quickly`, duration criteria and a candidate test. Save actual request
   and complete response JSON privately. Compare response analysis with the UI.
4. In a second PowerShell terminal at the new repository root, query the **same**
   returned UUID below with an independent database connection.

In the second terminal recreate `$ErrorActionPreference = 'Stop'`, `Assert-Native`,
`$port01Repo` (absolute new checkout path), `$port01Context` (recorded context),
`$port01Project = 'reqguard_rg04_v11'` and `$port01Compose` exactly as in step 1.
Run `Set-Location -LiteralPath $port01Repo`. Verify
`docker @port01Compose ps -q db` plus `Assert-Native` returns the recorded
`$port01DbId` before querying. Shell variables/functions do not cross sessions.
Later product commands also need `$env:UV_PROJECT_ENVIRONMENT` set to the recorded
`$port01Venv`, `$env:DOCKER_CONTEXT = $port01Context` and the synthetic
`$env:DATABASE_URL` from step 2. Recheck unexpected overrides in each new session
before setting these known values. Do not create another environment or database.

```powershell
$port01RunId = ([guid](Read-Host 'Paste the actual Run ID from the browser response')).ToString()
@'
BEGIN READ ONLY;
SET LOCAL TIME ZONE 'UTC';
SELECT run_id, provider, status, original_input, analysis_payload, created_at,
       analysis_payload IS NULL AS analysis_is_sql_null
FROM public.analyses WHERE run_id = :'run_id'::uuid;
SELECT count(*) AS matching_rows
FROM public.analyses WHERE run_id = :'run_id'::uuid;
COMMIT;
'@ | docker @port01Compose exec -T db psql -X -v ON_ERROR_STOP=1 -v "run_id=$port01RunId" -U reqguard -d reqguard
Assert-Native
```

Expected field-by-field comparison: exactly one row (`matching_rows = 1`);
`run_id`, `provider`, `status` equal the actual HTTP response and displayed UI;
`original_input` equals the exact untrimmed fixture. JSONB `analysis_payload`
must structurally equal HTTP `analysis`: every ambiguity term/explanation,
criterion, scenario title, ordered step and expected result. Ignore JSON object
key order/formatting; do not ignore array order or text. `analysis_is_sql_null = f`.
`created_at` must be non-null TIMESTAMPTZ rendered with UTC offset `+00`;
it is the database transaction-start timestamp. HTTP has no timestamp field,
so there is no response timestamp equality check. Never use a fabricated UUID.

The default manual workflow includes the supported HTTP 200 scenario only.
Whitespace HTTP 422/no-delta verification is covered by the isolated browser
specs (complete before/after snapshots and sentinel) and dated PORT-01-R1 evidence.
Other valid text creates an `unsupported_fixture` row with SQL NULL payload.
**Retain all manually created rows by default**, including uncertain outcomes.
No manual SQL DELETE is part of this workflow. Deletion of previously existing
data requires separate authorization outside this task.

### 4. Keep PostgreSQL available through verification

Proceed to the product checks, then the separately isolated browser E2E below.
Do not stop PostgreSQL before DB-dependent integration/smoke checks finish.
If request/COMMIT outcome is uncertain or UUID is missing, inspect before retrying:
a failure does not prove row absence. Shutdown instructions follow the checks.

---

## Run the checks

### Product and frontend

Use the product shell/environment from setup. The first two commands need no
running database; integration and smoke require the still-running initialized root Compose database and
`DATABASE_URL`. Node 24.15.0 is the frontend reference runtime.
Use the second product terminal for these checks; the manual Uvicorn may remain
running until shutdown. These tests clean only their generated UUIDs and retain
the manual demo row; record and re-query its UUID after checks.

```powershell
uv run --locked pytest -q tests/test_analyses.py tests/test_persistence_unit.py tests/test_ui.py
Assert-Native
$port01Node = node --version
if ($LASTEXITCODE -ne 0) { throw 'Node version check failed' }
if ($port01Node -ne 'v24.15.0') { throw 'Node reference runtime mismatch' }
node --test tests/ui.test.mjs
Assert-Native
uv run --locked pytest -q tests/test_postgres_integration.py
Assert-Native
uv run --locked python scripts/rg04_network_sql_smoke.py
Assert-Native
```

Integration tests fail on missing `DATABASE_URL` rather than silently skipping.
They use new UUIDs, independent committed reads, metadata/constraint checks,
rollback and targeted cleanup. The smoke starts/stops its own Uvicorn subprocess,
compares real HTTP with external container `psql`, deletes its own UUIDs and retains
Docker resources. Frontend tests use a DOM adapter, not a browser engine.
Avoid an unqualified full pytest run: offline evidence tests require the separate
runtime and external directory layout below.

### Independent Chromium → API → SQL (Windows)

[Three named Playwright scenarios](quality/browser/analyses.spec.ts) exercise real
FastAPI/PostgreSQL through Chromium:

- **Supported fixture:** HTTP 200, visible completed result, consistent run ID and
  stored fields, and an independently verified committed SQL row.
- **Invalid whitespace:** actual FastAPI HTTP 422, rejected input and an unchanged
  SQL before/after snapshot.
- **Unsupported fixture:** HTTP 200, visible unsupported result, `provider=fake`,
  `status=unsupported_fixture`, and an independently verified committed row with
  actual SQL NULL `analysis_payload`; original input, including surrounding
  whitespace, is preserved.

The scenarios compare full table deltas and preserve an independently recorded
baseline/sentinel while verifying ownership-scoped cleanup.

The [launcher](scripts/run_rg06b_e2e.py) requires Windows x64 CPython 3.12, Node
**24.15.0**, npm **11.12.1**, Compose **2.x or exactly 5.5.1**, a local named-pipe
Docker context/Linux engine, and a trusted checkout/private artifacts parent.
It rejects ambient `NODE_*`, `PW_TEST_*`, unexpected `PLAYWRIGHT_*`, Docker remote
overrides and Python project/path overrides. `PLAYWRIGHT_BROWSERS_PATH` is allowed.
The package lock pins Playwright **1.64.0** and pg **8.23.1**. Provision first:

```powershell
uv sync --locked --python 3.12
Assert-Native
$port01BrowserNode = node --version
if ($LASTEXITCODE -ne 0) { throw 'Node version check failed' }
if ($port01BrowserNode -ne 'v24.15.0') { throw 'Node version mismatch' }
$port01BrowserNpm = npm --version
if ($LASTEXITCODE -ne 0) { throw 'npm version check failed' }
if ($port01BrowserNpm -ne '11.12.1') { throw 'npm version mismatch' }
npm --prefix quality/browser ci --include=dev
Assert-Native
node quality/browser/node_modules/playwright/cli.js install chromium
Assert-Native
$port01PostgresImages = @(docker --context $port01Context image ls --quiet --no-trunc postgres:17.11-bookworm)
Assert-Native
if ($port01PostgresImages.Count -eq 0) {
    if ((Read-Host 'Image absent. Type DOWNLOAD to authorize downloading postgres:17.11-bookworm') -cne 'DOWNLOAD') {
        throw 'Image download not authorized; STOP'
    }
    docker --context $port01Context pull postgres:17.11-bookworm
    Assert-Native
}
uv run --locked --no-sync python scripts/run_rg06b_e2e.py
Assert-Native
```

Do not invoke `npm test` directly: config requires launcher metadata. The launcher
does no downloads/builds. It creates a fresh random Compose project/volume and
loopback ports with [its own Compose file](quality/browser/compose.rg06b.yaml),
independently of the root demo. It runs serially, without retries, and owns process
trees via Windows Job Objects. Exit zero requires exactly three named Chromium
scenarios, one passing result each, zero failures/unexpected outcomes, zero skips,
zero flaky results and zero retries. It also requires validated SQL evidence,
verified targeted cleanup, process completion and checked Docker teardown.
Required evidence includes `baseline.json`, `sentinel-plan.json`, supported response,
SQL and cleanup receipts, `invalid-sql.json`, `unsupported-response-id.json`,
`unsupported-sql.json`, `unsupported-cleanup.json` and `sql-cleanup.json`.
The final SQL receipt must report `CLEANED`, supported/invalid/unsupported checks
complete and no uncertainty; the harness cross-checks unsupported UUID, SQL NULL,
exact input, baseline/sentinel and zero remaining owned rows. These implemented
gates do not resolve the open D–J limitations or establish Windows execution.
Failures retain new resources/private artifacts; inspect before rerunning.
Receipts, results and failure traces/screenshots live in
`quality/browser/.artifacts/<uuid>/`; review/redact raw files before sharing.
RG-05 protected lifecycle admission remains a separate, incomplete scope.

### Shutdown only owned services; retain manual data

After product/integration/smoke and separate browser E2E finish, re-query the manual
UUID using step 3 to verify retention. Stop **only the foreground manual Uvicorn
started in step 2 with Ctrl+C in its original terminal**; verify its shutdown log
and port 8000 no longer listening. Do not kill a PID found by port lookup. If
another process owns the port, stop and investigate. The smoke owns its subprocess;
the browser launcher owns its Job Objects and random Docker resources.

In the original DB-owning session, compare the current resource IDs, labels,
mounts, ports, network membership and volume creation receipt with step 2. Never
infer ownership merely from matching names. If identity is unchanged and no
DB-dependent checks remain, stop the exact recorded container:

```powershell
$port01CurrentDbId = docker @port01Compose ps -q db
Assert-Native
if ($port01CurrentDbId -ne $port01DbId) { throw 'Container changed; do not stop' }
if ((Read-Host 'Type SAME after rechecking all recorded resource identities') -cne 'SAME') {
    throw 'Ownership unconfirmed; preserve state'
}
docker --context $port01Context stop $port01DbId
Assert-Native
$port01Stopped = docker --context $port01Context inspect --format '{{.State.Status}}' $port01DbId
Assert-Native
if ($port01Stopped -ne 'exited') { throw 'DB shutdown unconfirmed' }
```

Retain the volume, network, manual rows and private receipts. No broad Docker
cleanup, volume removal, pruning or manual data deletion is needed. Failed or
uncertain browser runs retain their new resources for separate ownership review;
do not manually clean them through the root demo procedure.

### Offline evaluator: separate Python 3.13.1

The product declares `>=3.12,<3.13` in [pyproject.toml](pyproject.toml).
Offline CI uses **CPython 3.13.1 / Unicode 15.1.0**; Python 3.12 supplies Unicode
15.0.0. This pins evaluator Unicode behavior, not product compatibility with 3.13.
The workflow exports pytest dependencies from the frozen lock, prunes httpx and
does not install the product under 3.13.

PowerShell reproduction of accepted modules (**fresh Windows setup/execution
unverified**), in a separate fresh terminal after the environment/configuration
review from step 1 (do not start Docker or run its resource section). Recreate
`Assert-Native` and `$ErrorActionPreference = 'Stop'`, enter the reviewed checkout,
and verify the reviewed immutable HEAD and tracked README as in step 0. Do not
inherit product `UV_PROJECT_ENVIRONMENT`,
`DATABASE_URL` or a virtualenv activation. All directories below are generated:

```powershell
$port01Repo = (Get-Location).Path
$port01Eval = Join-Path $env:TEMP ('reqguard-offline-' + [guid]::NewGuid().ToString('N'))
if (Test-Path -LiteralPath $port01Eval) { throw 'Evaluation directory already exists' }
New-Item -ItemType Directory -Path "$port01Eval/work" | Out-Null
uv venv --no-project --python 3.13.1 "$port01Eval/venv"
Assert-Native
$port01Python = Join-Path $port01Eval 'venv/Scripts/python.exe'
& $port01Python -c "import sys, unicodedata; print(sys.version, unicodedata.unidata_version); assert sys.version_info[:3] == (3,13,1) and unicodedata.unidata_version == '15.1.0'"
Assert-Native
uv export --frozen --only-group dev --prune httpx --no-emit-project --no-header --output-file "$port01Eval/requirements.txt"
Assert-Native
uv pip sync --python $port01Python --require-hashes --only-binary :all: "$port01Eval/requirements.txt"
Assert-Native
$env:PYTHONDONTWRITEBYTECODE = '1'
$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD = '1'
$env:PYTEST_ADDOPTS = ''
Set-Location "$port01Eval/work"
& $port01Python -m pytest -v -ra --strict-config --strict-markers -c "$port01Repo/pyproject.toml" -o addopts= -p no:cacheprovider --basetemp="$port01Eval/pytest-tmp" --junitxml="$port01Eval/results.xml" "$port01Repo/tests/test_evaluation_dataset.py" "$port01Repo/tests/test_evaluation_hard_fail.py" "$port01Repo/tests/test_evaluation_metrics.py" "$port01Repo/tests/test_evaluation_evidence.py" "$port01Repo/tests/test_evaluation_fake_provider.py" "$port01Repo/tests/test_evaluation_execution.py"
Assert-Native
Set-Location $port01Repo
```

External cwd and sibling `basetemp` are required by evidence fixtures.
Symlink/junction outcomes depend on OS and Windows privileges; a Windows skip
profile is not Linux acceptance. D2 deadline cases include simulated time, not
measured live-provider latency. Authoritative per-job selectors and strict JUnit
gates are in the workflow below. Offline tests need no AI API, DB or Docker;
environment bootstrap may need downloads.

---

## Coverage and GitHub Actions evidence

The records below retain their original dates, source revisions and execution
limits. See [Actual Execution Evidence](#actual-execution-evidence) for the
separate P, H and exact-B records. The listed Actions runs do not establish
execution of a standalone product-Python suite or current all-suite coverage.

Standalone DB integration, Compose and network/SQL smoke procedures do not
inherit the hosted RG-06D ownership protections. A DSN, UUID or volume label
alone grants no execution or cleanup authority. Any separately authorized local
procedure requires independently established target identity and ownership,
permitted operations, and a cleanup and recovery plan. Existing STOP conditions
apply.

PORT-01 local validation on 2026-10-25: the three product modules listed above
returned **28 passed, 1 Starlette/httpx deprecation warning** under the existing
Python 3.12.10 environment, using `python -u -m pytest -q -p no:cacheprovider`
with those explicit paths, bytecode disabled and plugin autoload disabled.
The sandbox attempt produced no result and was interrupted; the repeat outside
the sandbox exited 0. `node --test tests/ui.test.mjs` returned **11 passed**.
This reused environment is validation evidence, not a clean-checkout prerequisite;
the documented `uv sync` / `uv run` setup path remains unverified for PORT-01.
Historical PORT-01 static checks: eight then-current PowerShell blocks parsed,
local links/inputs matched tracked files, `docker compose config -q` and
`git diff --check` exited 0. That count/config execution does not describe this
RG-README-02 revision; no Docker command was executed for the correction.

| Layer | Sources / checks | Evidence boundary |
| --- | --- | --- |
| API contract | [test_analyses.py](tests/test_analyses.py) | Fixture, distinct UUIDs, validation, unsupported input, OpenAPI; persistence stub. |
| Persistence unit | [test_persistence_unit.py](tests/test_persistence_unit.py) | Mapping, binding, COMMIT boundary, sanitized failures/no retries; no real DB. |
| UI HTTP / frontend | [test_ui.py](tests/test_ui.py), [ui.test.mjs](tests/ui.test.mjs) | Routes/assets and API mapping use Python test seams. Frontend request/state/errors and text rendering use a DOM adapter with a [standalone workflow](.github/workflows/rg-ui-contracts.yml); Python UI HTTP tests remain separate. |
| Real DB / smoke | [test_postgres_integration.py](tests/test_postgres_integration.py), [smoke](scripts/rg04_network_sql_smoke.py) | Committed reads, exact schema, constraints, rollback, SQL NULL and targeted cleanup. Not standalone Actions jobs. |
| Browser E2E | [analyses.spec.ts](quality/browser/analyses.spec.ts), [CI harness](scripts/run_rg06d_ci.py), [workflow](.github/workflows/rg06d-e2e.yml) | Three Chromium scenarios: supported, invalid whitespace and unsupported; real UI/HTTP/SQL, SQL NULL, preserved input, sentinel and cleanup receipts. |
| Offline rules / metrics | [dataset](tests/test_evaluation_dataset.py), [hard-fail](tests/test_evaluation_hard_fail.py), [metrics](tests/test_evaluation_metrics.py) | 297 expected cases; synthetic data, mechanical rules, aggregation and incomplete-evidence gates. |
| Evidence integrity | [evidence tests](tests/test_evaluation_evidence.py) | 173 expected cases; Linux gate requires 171 passes and exactly two NTFS-only skips, plus real POSIX symlink passes. |
| Fake execution | [provider](tests/test_evaluation_fake_provider.py), [execution](tests/test_evaluation_execution.py) | 101 expected passes. The exact-identity gate covers deterministic outputs, provenance, simulated deadlines, cooperative fake-provider cancellation and partial failure. |

Accepted post-merge Linux CI (owner/RG-00 review evidence, 2026-11-01) at
`ca03b640bfaa5c8691efda620e993ed5a38242db`:
[RG-06D 41321279317](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/41321279317)
and [RG-07C 41321279225](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/41321279225)
succeeded. The accepted Chromium result is **3/3 PASS**, including unsupported SQL
NULL persistence and targeted cleanup. The 2026-11-01 correction had no associated
CI or runtime execution. Accepted Linux results leave this Windows procedure
unverified.

Historical run metadata and job/step conclusions were verified read-only through the
GitHub API on **2026-10-27**. Both runs are completed/success, push to `main`,
attempt 1, at **`3b04823484222c1063d3f58f428535198c8be10e`**, completed on
2026-10-26. This is Linux hosted evidence, not literal Windows execution or a run
of the then-uncommitted RG-README-02 revision. Logs/artifact bytes were not re-audited here.

| Historical workflow run (2026-10-27 review) | Verified job conclusions |
| --- | --- |
| [RG-06D — 40362887104](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40362887104) | [e2e](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40362887104/job/121712748700): success; harness, privacy publication, upload/final gate and Stop containers steps success. |
| [RG-07C — 40362887081](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40362887081) | [evaluator](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40362887081/job/121712748210), [evidence integrity](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40362887081/job/121712747471), [fake execution](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40362887081/job/121712748116): success, including strict count/identity gates. |

[Accepted PORT-01-R1 documentation commit](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/commit/3b04823484222c1063d3f58f428535198c8be10e)
and [manual runtime evidence index](docs/evidence/PORT-01-R1_MANUAL_RUNTIME_CLOSURE_2026-10-26.md)
record RG-00's supplied Phase A/Phase B acceptance and independent seven-file
verification for the Codespace manual UI → HTTP → SQL path at `ce72c5b`.
Positive response/full JSONB equality and whitespace 422 with identical complete
exported snapshots are dated primary-file findings. Runtime baseline/capture
provenance and shutdown remain **OPERATOR RECEIPT SUPPORTED** where specified.
The manual row and volume were retained; SQL DELETE was not authorized.
Private originals are not public download links and are not reproduced here.
This acceptance does not release Portfolio V1.0 or establish Windows reproduction.

Historical verification through GitHub API on **2026-10-25**: remote `main` then and both following
completed **successful** runs use baseline
`ce72c5bb6f35b1935bb0c3dee1fa15b1b1aef40a`. This is dated evidence, not a promise
that a later commit or local environment passes.

| Workflow / baseline run | Jobs and reviewable evidence |
| --- | --- |
| [RG-06D — run 40175289284](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40175289284) | [e2e](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40175289284/job/121114515959): success. Ubuntu 24.04, Python 3.12.10, uv 0.11.22, Node 24.15.0/npm 11.12.1, Chromium 1248, digest-pinned PostgreSQL 17.11. |
| [RG-07C — run 40175289231](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40175289231) | [evaluator](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40175289231/job/121114515460), [evidence-integrity](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40175289231/job/121114515647), [fake-execution](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/40175289231/job/121114515635): all success. [Selectors/gates](.github/workflows/rg07c-evaluator.yml) require counts/outcomes above under isolated Python 3.13.1. |

RG-06D runs on PRs, pushes to `main` and manual dispatch; RG-07C runs on pushes to
`main` and PRs targeting `main`. These are independent workflows, not an aggregate
unit/integration/browser job. Action revisions are pinned by full SHA.

For E2E review, inspect job logs and the run's **Artifacts** section. The API listed
`rg06d-40175289284-1` (ID `12591414068`, 12,200 bytes, not expired at verification;
expiry `2026-11-01T09:07:00Z`). Artifact bytes and individual logs were **not
downloaded/re-audited for PORT-01**. That historical two-scenario harness required
two passing results,
zero failures/skips/flaky/retries, `CLEANED` SQL evidence and verified process
shutdown. Publication/upload success and an artifact ID are additional final gates.
The safe artifact contains named JSON receipts/reports, redacted text logs and
a hash manifest with seven-day retention; binary traces/screenshots are excluded.
The offline workflow has job logs but no artifact upload step. Expiration limits
later inspection, without changing the dated run conclusion. GitHub service
disposal is outside harness attestation; inspect job cleanup logs separately.
Hard cancellation/runner loss can interrupt receipts and publication.

---

## AI Quality: what is established

The [evaluation specification](docs/ai-quality/RG-07A_EVALUATION_SPEC_v1.md) and
[synthetic dataset](reqguard/evaluation/datasets/rg07a-synthetic-v1.json) define an
offline evaluation contract. Implemented components cover strict dataset loading,
hard-fail rules, metric/gate aggregation, immutable evidence and fake execution.
See [evaluator evidence](docs/ai-quality/RG-07B-02_IMPLEMENTATION_EVIDENCE.md),
[metrics evidence](docs/ai-quality/RG-07B-03_IMPLEMENTATION_EVIDENCE.md),
[evidence integrity](docs/ai-quality/RG-07D-D1_IMPLEMENTATION_EVIDENCE.md), and
[fake execution contract](docs/ai-quality/RG-07D-D2_EXECUTION_CONTRACT.md).

Passing tests establish deterministic mechanical verification of supplied synthetic
inputs/evidence. They do not establish live-model reasoning, semantic correctness
or completeness, authentic human annotations, comprehensive Unicode conformance or
production AI safety. Missing assessment/provenance must not become a passing
quality verdict. The offline fake provider is distinct from the product's single
authored fixture. Deadline and cancellation checks exercise cooperative fake
execution, including simulated time. They provide no assurance of hard
termination, live-provider cancellation or measured live-provider latency.
No model key or paid call is needed.

---

## Published scope, local RG-05 work and historical evidence

The demo uses tracked product, schema, browser package and evaluator files only.
Local/untracked `quality/api/` orchestration, shim, package/config/specs,
`ChatGPT file/` handoffs and RG-04 evidence reports are **not clean-checkout
requirements or published functionality**. Their results cannot substitute for
published browser/CI evidence. A small tracked RG-05 native source/test/build subset
exists; it does not make local orchestration complete or runnable from a clone.

Preserved historical references:

- [RG-05 closure matrix](docs/rg05/RG-05-V2.1_B01-B10_CLOSURE_MATRIX.md): accepted
  supplementary L1 syntax/type exit 0 (no preserved log), L2 compilation/linking,
  L3 18/18 synthetic tests. Protected-build acceptance and operational Win32
  security remain OPEN; the RG-05 lifecycle is incomplete.
- [Supplementary runbook](docs/rg05/SUPPLEMENTARY_REPRODUCTION.md): environment
  blocked / fresh reproduction unverified. Native procedures remain separate
  from this demo and retain their own execution requirements.
- [RG-07C implementation evidence](docs/ai-quality/RG-07C_IMPLEMENTATION_EVIDENCE.md),
  [D1 CI evidence](docs/ai-quality/RG-07D-D1_CI_IMPLEMENTATION_EVIDENCE.md), and
  [D2 CI evidence](docs/ai-quality/RG-07D-D2_CI_IMPLEMENTATION_EVIDENCE.md) retain
  implementation-time local results and limitations. Historical “CI NOT RUN”
  statements describe that time; dated hosted baseline runs above supersede
  them for current portfolio CI evidence.
- [RG-04 capture commit](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/commit/433a4194a36325f017d877d8d5a812ce4396fd5f)
  preserves accepted persistence history; its historical 43-pass result is not a
  current all-suite selector or a fresh reproduction result.
- RG-06B implementation at
  [`9bf28ec`](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/commit/9bf28ecba68be0e4b40b298a6bab24b6297f6f6a)
  and RG-06D implementation at
  [`1ff5b19`](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/commit/1ff5b19ccf7f112931b69386f1543a8eeb829d33)
  retain their historical implementation/NOT RUN boundaries. The dated hosted
  RG-06D results above are distinct; no Windows RG-06B runtime PASS is newly claimed.
- [Baseline README](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/blob/ce72c5bb6f35b1935bb0c3dee1fa15b1b1aef40a/README.md)
  preserves the detailed earlier RG-06B/RG-06D implementation narrative in Git history.

Authentication, production deployment, live-model semantic evaluation and a complete
RG-05 lifecycle are not demonstrated. k6, axe-core and ZAP belong to a separate
future project. Old AI QA Assistant results are not ReqGuard evidence.

---

## Author

Kateryna Yeromenko

GitHub: [Yeromenko-Kateryna](https://github.com/Yeromenko-Kateryna)
