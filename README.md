# windows-runner-smoke

Smoke test: GitHub Actions Windows runner (`windows-latest`) as the agent-side
Windows access path — no laptop, no card, $0.

- Public repo: standard runners are free and unmetered on public repos.
- Workflow `.github/workflows/smoke.yml` proves a Windows runner boots,
  reports OS/toolchain info, runs a PowerShell script, and uploads an artifact.
- Part of the permanent rule: agent works fully independently of AL's devices
  (RustDesk/Tailscale discarded). See bedah report:
  `workspace/research/BEDAH-JALUR-WINDOWS-AGEN-20261206.md`.
