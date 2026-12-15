<p align="center">
  <img src="./assets/project-banner.svg" width="100%" alt="ReqGuard Quality Platform — System Integration and AI Quality">
</p>

<h3>Project Overview<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

How can a QA engineer verify that a result displayed in the browser is not only correct at the API boundary, but also matches the data committed to the database?

ReqGuard is a requirements-analysis learning platform that connects a browser interface, a FastAPI service and PostgreSQL. It explores system-level quality through automated browser, HTTP and database checks, with a separate offline AI evaluation component.

The product uses a deterministic fake provider, not a live AI model. The evaluation component checks synthetic inputs and evidence against defined rules, rather than evaluating real-world model reasoning.

**Showcase scope:** Code and historical CI evidence walkthrough only. Do not execute the reproduction guide, provision services, run tests or dispatch workflows without separate authorization and environment admission. Formal release and literal Windows reproduction remain blocked or unauthorized as detailed below.

<h3>QA Engineering Focus<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

- **System integration:** trace a browser submission through a real HTTP response to a committed database row using `run_id`.
- **API contracts:** distinguish successful, invalid and unsupported input; verify status codes, validation and response semantics.
- **Database validation:** use an independent SQL connection to check persisted input, response data and SQL NULL behavior.
- **Test data lifecycle:** check owned rows, preserve sentinel records and verify targeted cleanup within the hosted test harness.
- **Frontend reliability:** check loading state, duplicate submission prevention, readable errors, uncertain network outcomes and safe text rendering.
- **AI Quality:** evaluate deterministic rules, metrics, evidence integrity and fake-provider execution using a synthetic dataset.
- **Traceability:** connect requirements and risks to test sources and revision-specific execution records.

<h3>System Architecture<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

```text
Browser UI  ── POST /analyses ──>  FastAPI  ── INSERT + COMMIT ──>  PostgreSQL
    │                                │                               │
    └── Playwright UI / HTTP checks ─┘                               │
                    └──────── Independent SQL verification ────────┘

Separate offline evaluation:
  Synthetic dataset and deterministic evaluation contracts
  ├─ Dataset loading, hard-fail rules and metrics
  ├─ Evidence integrity verification
  └─ Fake-provider execution and cooperative cancellation
```

The product accepts a non-blank string of 1–2000 characters and preserves the original input. Its single supported fixture, `The user can quickly reset their password`, returns an authored analysis of ambiguity and missing measurable criteria. Other valid input returns `unsupported_fixture` with `analysis: null` in the API response, while PostgreSQL stores the analysis payload as SQL NULL. Both valid outcomes persist; invalid requests return HTTP 422 before provider or persistence. A successful response follows an acknowledged commit.

An authored candidate test is an output of the fixture, not an executed password-reset test. An uncertain commit acknowledgement or network outcome may leave a row despite no success response; there is no automatic retry. See the [API implementation](./reqguard/main.py), [persistence layer](./reqguard/persistence.py) and [database schema](./db/001_init.sql).

**Three browser scenarios**

| Scenario | UI / HTTP assertion | Independent database assertion |
| --- | --- | --- |
| Supported requirement | Visible completed result, HTTP 200 | Committed row matches response and original input |
| Invalid whitespace | Validation error, HTTP 422 | SQL data unchanged |
| Unsupported requirement | Visible unsupported result, HTTP 200 | Original input preserved; SQL NULL analysis |

[Explore the Chromium test source](./quality/browser/analyses.spec.ts) · [Requirements and risk traceability](./docs/portfolio/TRACEABILITY_MATRIX.md)

<h3>Verification Highlights<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

**Historical evidence — not a fresh run of this documentation revision.**

### B — published documentation baseline

On 22 November 2026, three hosted GitHub Actions runs and five jobs completed successfully (attempt 1, push to `main`) at [`76164a0`](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/tree/76164a0e71357cd6dbe9188294f899c155cbdb34).

| Quality layer | Historical workflow | Recorded result |
| --- | --- | --- |
| Browser → API → PostgreSQL | [RG-06D](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45023788582) | Success |
| Frontend DOM contracts | [RG-UI](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45023788547) | Success |
| Offline AI evaluation | [RG-07C](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45023788642) | Success |

**Evidence access note (15 December 2026):** The three linked historical GitHub Actions run pages displayed “Page not found” during authenticated browser checks. Authenticated GitHub REST still returned all three run records and five job records for the exact revision identified above. No artifacts were listed, and log availability was not established. The links remain historical references; direct browser access is not guaranteed.

These conclusions are supported by accepted run metadata and corroborated strict gates. Primary B receipt bytes were not inspected in the accepted review; availability of archived B artifacts is unknown.

### P — separately retained execution receipts

The detailed accepted receipts from 21 November 2026 belong to a different revision, [`4640729`](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/tree/4640729a9662ef76922f6b22243edb41db65d486).

| Evidence area | Accepted historical result |
| --- | --- |
| [P01 — browser, HTTP and SQL](./docs/portfolio/EVIDENCE_INDEX.md#p01) | 3 browser scenarios; recorded owned cleanup and sentinel preservation |
| [P02 — frontend DOM contracts](./docs/portfolio/EVIDENCE_INDEX.md#p02) | 11 passing cases, separate from real-browser E2E |
| [P03 — deterministic offline evaluation](./docs/portfolio/EVIDENCE_INDEX.md#p03) | 297 dataset/rule/metric passes; 171 evidence-integrity passes and 2 expected NTFS-only Linux skips; 101 fake-execution passes |

These results are separate evidence categories and are not an aggregate current test count. Chromium coverage does not establish Firefox or WebKit coverage. The offline evaluation results do not establish live-model semantic quality. Private retained receipts are not public download links, and historical artifacts may require authentication or may have expired.

The accepted documentation revision [`111497c`](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/tree/111497c9016b19c9ad2c06a342c6221fce3a20dc) was statically reviewed on 1 December 2026; no fresh CI or runtime was executed for that documentation delta. Historical H, P and older execution records retain their original revision identities; see the detailed history below.

<h3>Explore the Project<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

**Start with evidence**

- [Traceability Matrix](./docs/portfolio/TRACEABILITY_MATRIX.md) — requirements, risks, test identities and evidence boundaries.
- [Evidence Index](./docs/portfolio/EVIDENCE_INDEX.md) — historical CI, source revisions, receipt custody and limitations.

**Testing implementation**

- [Browser integration scenarios](./quality/browser/analyses.spec.ts) — Playwright, HTTP and independent SQL assertions.
- [Owned cleanup](./quality/browser/owned-cleanup.ts) and [CI harness](./scripts/run_rg06d_ci.py) — scoped ownership and execution evidence controls.
- [Frontend contracts](./tests/ui.test.mjs) — DOM-adapter tests for UI state and rendering, separate from browser E2E.
- [API contracts](./tests/test_analyses.py), [persistence unit tests](./tests/test_persistence_unit.py) and [UI HTTP tests](./tests/test_ui.py) — separate Python test seams.
- [PostgreSQL integration](./tests/test_postgres_integration.py) and [network/SQL smoke source](./scripts/rg04_network_sql_smoke.py) — standalone source, not covered by the hosted harness's ownership guarantees.

**Offline AI evaluation**

- [Evaluation specification](./docs/ai-quality/RG-07A_EVALUATION_SPEC_v1.md) and [synthetic dataset](./reqguard/evaluation/datasets/rg07a-synthetic-v1.json).
- [Evaluator modules](./reqguard/evaluation) — dataset loading, hard-fail rules, metric aggregation, evidence integrity and fake execution.
- [Fake execution contract](./docs/ai-quality/RG-07D-D2_EXECUTION_CONTRACT.md) — cooperative execution, simulated deadlines and documented limitations.

<h3>Technology Stack<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

`Playwright` `TypeScript` `Python` `FastAPI` `Pydantic` `PostgreSQL` `Psycopg` `pytest` `JavaScript` `Node.js` `Docker Compose` `GitHub Actions`

The product uses Python 3.12; the separate offline evaluator CI pins Python 3.13.1 and Unicode 15.1.0. Docker Compose describes the local service setup, not an authorized or verified fresh local installation.

<h3>Scope &amp; Limitations<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

This is a non-executable code-and-evidence case study. Historical CI does not establish current-revision all-suite coverage, clean installation, standalone product-Python/real-DB execution, live AI quality or production readiness. Authentication and production deployment are not demonstrated.

- **Execution safety:** standalone Compose, DB integration and network/SQL smoke do not inherit hosted ownership protections. Target identity, ownership, authorized operations and cleanup/recovery must be independently established before any separately admitted execution. Do not launch or clean up resources using this showcase.
- **Platform:** Windows main-guide literal reproduction remains blocked; the qualified Windows R2.3 demo is separate and does not prove that guide. Ubuntu CI does not establish Windows behavior.
- **Evidence:** scoped Git-metadata sanitization is not universal privacy protection; raw pre-sanitization bytes are unavailable. Private receipt custody and current archived artifact availability retain their documented limits.
- **AI:** deterministic evaluation is mechanical; cooperative fake cancellation and simulated deadlines establish neither hard termination nor live-provider cancellation or latency. No live model or paid model call is required for the accepted offline scope.

**Status retained:** `EMPLOYER_READINESS = READY_WITH_EXPLICIT_LIMITATIONS` (project-level code-and-CI showcase only); `FORMAL_RELEASE = NOT_AUTHORIZED`. This is not a statement of overall career/application readiness or authorization to execute.

<details>
<summary><strong>Technical controls, historical verification and original documentation</strong></summary>

### Published scope and release gates

- `RG05 = BLOCKED`
- `G05 = DEFERRED BY OWNER / NOT SATISFIED`
- `PRELAUNCH_DECISION = REFUSE`
- `STAGE_B = NOT_AUTHORIZED`
- `RELEASE = NOT_AUTHORIZED`
- `WINDOWS_README_LITERAL_REPRODUCTION = BLOCKED`
- `RUNTIME_SAFETY_D_TO_J = OPEN`
- `PUBLIC_REVIEW_RECORD = UNRESOLVED`

G06/G09 FS-B1 and G02/G03 retain their existing dispositions; see the evidence index. The private Docker-config proposal is not adopted or implemented. The tracked RG-05 native subset does not establish the complete local orchestration or operational Win32 isolation; untracked RG-05 work and private handoffs are not clean-checkout requirements. The [RG-05 closure matrix](./docs/rg05/RG-05-V2.1_B01-B10_CLOSURE_MATRIX.md) records supplementary L1/L2 and 18/18 synthetic L3 results, with protected-build and operational security still open. The [supplementary runbook](./docs/rg05/SUPPLEMENTARY_REPRODUCTION.md) retains its own blocked environment and reproduction status. Neither is authorization to execute.

Runtime safety dependencies D–J remain open: root Compose resource ownership/races; network/SQL target identity and incomplete ownership checks; standalone integration cleanup; browser-launcher inspection/use races and schema source path; mutable local PostgreSQL image tag; Windows compatibility; evidence custody and non-atomic validation/copy/publication. Commit acknowledgement ambiguity and termination can leave resources or incomplete evidence. No universal cleanup or safety guarantee is claimed.

### Historical execution provenance

H (`9606662a5e7c895d792794a43bf349f1d426446c`): three successful attempt-1 push(main) runs on 22 November 2026 — [browser](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45019571841), [frontend](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45019571836), [offline evaluator](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/actions/runs/45019571833). These are distinct from B and P.

Older PORT-01 local evidence (25 October 2026: 28 product tests and 11 DOM-adapter cases passed in a reused environment, with one deprecation warning and a preceding interrupted sandbox attempt), hosted October/November runs, Codespace manual evidence and implementation-time D1/D2 records remain revision-specific. The [manual runtime evidence index](./docs/evidence/PORT-01-R1_MANUAL_RUNTIME_CLOSURE_2026-10-26.md) preserves the qualified manual path and custody/ownership limitations. Historical results cannot replace a fresh clean-checkout or Windows reproduction result.

### Original technical guide — preserved, not authorized for execution

The [complete previously accepted README at 111497c](https://github.com/Yeromenko-Kateryna/reqguard-quality-platform/blob/111497c9016b19c9ad2c06a342c6221fce3a20dc/README.md) preserves the original architecture description, all eight PowerShell blocks, setup/reproduction steps, historical run and receipt references, documentation provenance, detailed coverage table, platform conditions and STOP gates without alteration. It is an archival source for reading only. The original guide's Step 0 public exact-revision review requirement is unresolved; neither this README nor a documentation approval satisfies it. Do not follow the archived commands.

The [Traceability Matrix](./docs/portfolio/TRACEABILITY_MATRIX.md) and [Evidence Index](./docs/portfolio/EVIDENCE_INDEX.md) remain unchanged. Historical references to earlier guide revisions are intentional, not new release approvals. Portfolio V1.0 has not been declared released.

</details>

<h3>About This Portfolio<br><img src="./assets/divider.svg" width="100%" alt=""></h3>

Personal learning project developed with substantial AI assistance, presented with revision-specific evidence and explicit limitations.

**Kateryna Yeromenko** · Junior QA Engineer / Test Automation

[Back to the QA portfolio](https://github.com/Yeromenko-Kateryna)
