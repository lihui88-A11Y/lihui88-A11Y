# Hi, I'm Lihui Yu

Software Development Engineer in Test (SDET) focused on **cloud IaaS / SDN quality engineering, test reliability automation, CI/CD diagnostics, and evidence-gated AI QA workflows**.

## Featured Open-Source Engineering Demos

### 1. [sdet-ci-diag-toolkit](https://github.com/lihui88-A11Y/sdet-ci-diag-toolkit)
Practical SDET utilities built with Python (zero external dependencies, full automated checks):
- **CI First-Failure Diagnoser (`ci_diag/`)**: Locates the earliest root assertion/infra/script failure and prevents late JUnit/artifact upload errors from masking real defects.
- **Diff Risk & False-Green Mapper (`change_impact/`)**: Maps `git diff` paths to targeted regression suites while flagging deleted assertions, added `@skip`, and swallowed exceptions.
- **Async Cleanup & HTML Defect Reporter (`ui_reporter/`)**: Demonstrates bounded polling, guaranteed `finally` cleanup on failure, and `Partial/Unknown`-safe HTML defect reporting.

### 2. [qa-agent-workflow-portfolio](https://github.com/lihui88-A11Y/qa-agent-workflow-portfolio) *(Private preview — ready to open on request)*
Evidence-gated QA orchestration demo preventing AI agents from falsely marking unverified runs as `PASS`:
- Local synthetic async IaaS API (`127.0.0.1`) testing HTTP 202 vs terminal resource state and cleanup retry recovery.
- Append-only `direct_recorded` observation ledger isolated from independently reviewed release state.
- Adversarial false-pass benchmark (`10/10` trap interception) + Skill contract verification.

## Core Focus Areas

- **Cloud & Network Testing**: Asynchronous task state machines, control-plane vs data-plane validation, resource reservation/cleanup, HA failover recovery.
- **Test Engineering**: Python (`unittest` / `pytest`), API/CLI/Web automation, fixture cleanup guarantees, CI/Nightly failure triage.
- **AI Reliability in QA**: Structured contracts, SHA-256 evidence digests, and deterministic gates over prompt-only workflows.

> Note: All public repositories use independently implemented synthetic models and anonymized sample fixtures; no employer source code, internal endpoints, or credentials are included.
