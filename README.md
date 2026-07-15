# dynamo/log-report — fixed Terminal-Bench 2 (Harbor) task

Parse an Apache-style access log (`/app/access.log`) into a small JSON report
at `/app/report.json` with keys `total_requests`, `unique_ips`, `top_path`.

## Layout

```
log-report/
  task.toml                 # TB2 Harbor task config
  instruction.md            # agent-facing prompt + numbered success criteria
  environment/
    Dockerfile              # approved base pinned by @sha256; bakes pytest + pytest-json-ctrf
    access.log              # task input
  solution/
    solve.sh                # oracle entrypoint
    solve.py                # reference implementation (writes /app/report.json)
  tests/
    test.sh                 # runs pytest; writes /logs/verifier/{reward.txt,ctrf.json}
    test_outputs.py         # asserts real values, 1 test per success criterion
```

## What was broken (four axes)

- **Format** — `task.toml` `artifacts` was a string pointing at the wrong file
  (`"/app/out.json"`); fixed to the top-level array `["/app/report.json"]`.
- **Environment** — Dockerfile used `FROM python:latest` (never allowed) and
  `COPY solution_hint.py` leaked the reference solution into the agent image.
  Fixed to an approved base pinned by `@sha256` digest; removed the leaked file.
- **Verifier** — tests only checked the file existed/was non-empty (gameable);
  `test.sh` wrote `reward.txt` to `/app/` and produced no `ctrf.json`. Fixed to
  assert the real computed values and write `reward.txt` + `ctrf.json` to
  `/logs/verifier/`.
- **Instruction** — vague, no output path/format, no success criteria. Rewritten
  with the exact absolute path, JSON schema, and 4 numbered criteria that map 1:1
  to the tests.

## Verification evidence

| Run | reward | ctrf summary |
|---|---|---|
| `-a oracle` | **1** | 4 tests, 4 passed, 0 failed |
| `--agent nop` | **0** | 4 tests, 0 passed, 4 failed |
| bugged solution (`total_requests: 7`, wrong `top_path`) | **0** | 2 passed, 2 failed (`assert 7 == 6`) |

Four-way path consistency: instruction == `task.toml` artifacts == verifier
assertions == what `solve.py` writes → all `/app/report.json`.
