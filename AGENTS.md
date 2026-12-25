# CHIMERA Repo Session Rules

Status: repo-level recovery copy created on 2026-07-31 after workspace-root
control files were lost once.

Use this file when the parent workspace `AGENTS.md` is missing or when a fresh
clone starts directly in this repository. If the parent workspace file exists,
read it first; the stricter rule wins.

## Startup

1. Identify the active `chimera-pq` worktree before editing or proving anything.
2. Read `README.md`, `docs/EXECUTION_MODE_NO_TIMELINES.md`,
   `docs/AI_ARCHITECT_LIFECYCLE_GUARD.md`,
   `docs/AI_ARCHITECT_ALGORITHM_COVERAGE.json`, and the newest
   `docs/MESH_SESSION_HANDOFF_*.md`.
3. Run safe local guards before broad work:
   - `just session-process-guard`
   - `just handoff-process-check`

## Hard Rules

- Do not claim `done`, `pass`, or `готово` without direct evidence for the
  exact requested outcome.
- Lab proof is not live stand proof.
- Release/install proof must use the published release path only: no `scp`,
  `rsync`, local tarball copy, target `cargo`, or target `git clone`.
- Runtime/network proof must run on authorized SSH stand nodes, not by mutating
  the controlling PC.
- Do not change local routes, DNS, firewall, proxy, VPN, or desktop networking
  on the controlling PC unless the user explicitly orders it.
- Do not expose or commit stand addresses, hostnames, usernames, local machine
  paths, ports, tokens, passwords, keys, or payload bytes.
- Do not hardcode stand-specific values into product logic or defaults.
- CHIMERA is a symmetric WEAVE mesh node. Do not describe the product as a VPN
  or proxy normal path.

## Shared Rust performance engineering

When a task involves Rust implementation, review, profiling, benchmarking, toolchain updates or performance work:

- Load the common `rust-performance-engineering` Skill.
- If the system Skill Registry has not assigned it yet, read the single canonical source in AWP: https://github.com/neo-2022/Agent-Workspace-Platform/blob/main/skills/rust-performance-engineering/SKILL.md. Do not fork or duplicate its contents in this repository.
- Enforce the platform-wide latest-stable policy in this workspace: root `rust-toolchain.toml`, `Cargo.toml` (`rust-version`), CI and release workflow must all select the current stable Rust; do not retain or reintroduce a stale numeric pin. Toolchain/MSRV changes are a coordinated transaction and must pass the complete CI/ship-readiness gates. The active upgrade is tracked separately in the dedicated toolchain PR.
- This workspace sets `unsafe_code = "forbid"`. That stricter rule is absolute: do not introduce unsafe blocks, inline assembly, unsafe SIMD intrinsics, raw-pointer operations or unsafe trait implementations, even when a benchmark suggests a speedup.
- Performance changes must use the existing CHIMERA lifecycle, session/process guards and ship-readiness evidence. Lab or microbenchmark gains are not live-stand proof.

## Serious Work

For non-trivial CHIMERA work, follow the AI Architect lifecycle in
`docs/AI_ARCHITECT_LIFECYCLE_GUARD.md` and the tactical cycle:

```text
ANALYSIS -> PLAN -> TEAM_CRITIQUE -> IMPLEMENTATION -> TEAM_CHECK -> FIX
-> RECHECK -> FINAL_AUDIT -> REPORT
```

When real subagents are available, use them for independent critique/checks.
Their review must include interdisciplinary checks from
`docs/AI_ARCHITECT_ALGORITHM_COVERAGE.json`; a software-only opinion is not
enough for a serious pass.

## Closeout

Before final status, run the relevant truth gates and report:

- Status
- Evidence
- What is not covered
- Risks or blocker

