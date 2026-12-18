# John Nikhil

Execution-verified agent systems, test-time search, and RLVR over sandboxed code.

## Flagship work

### [ak-swarm](https://github.com/johnnikhil77/ak-swarm)

PUCT MCTS and Best-of-N search plus GRPO, over a Docker sandbox, for repairing code and optimising GPU kernels.
A candidate is rewarded only if it is fully correct, and only then for being faster.

- Two-stage reward-hacking defence. A static AST/diff scan rejects candidates before they run. Inside the
  sandbox, the harness computes reference outputs and timings before importing the candidate, times it on inputs
  it has never seen, re-checks the torch namespace after every call, and reports on a nonce-tagged channel.
- Red-teamed with a checked-in hack zoo of 34 exploits and 20 honest solutions, re-run in CI: 18 exploits are
  rejected before execution, 10 are stopped at runtime, 4 run but gain nothing, and 2 (a forged pytest summary
  and overfitting to visible tests) are still paid and documented.
- Sandbox: no network, read-only root, all capabilities dropped, uid 65534, memory/CPU/pids limits, `noexec`
  tmpfs. Each control has an enforcement test that runs in real containers in CI.
- GRPO written from the loss up: group-normalised advantages, clipped surrogate, k3 KL to the adapter-disabled
  base model, gradient-checked in tests.
- Status: infrastructure verified on CPU. CI runs 137 tests on Python 3.11 and 3.13 plus 11 in real
  containers, `mypy --strict` and the hack zoo. No model-quality result yet: the only real-model run
  (Qwen2.5-Coder-0.5B, 2 GRPO steps on CPU) had pass rate 0.

### [vaynex](https://github.com/johnnikhil77/vaynex)

Decision-support API and operator console for public-infrastructure incidents: event, dependency graph,
deterministic cascading-risk score, recommendation, human accept/reject, append-only audit log.
FastAPI, PostgreSQL/PostGIS, Alembic, Redis, Next.js.

- The optional LLM step is one call with a deterministic fallback; risk scores and recommendations do not
  depend on it.
- Status: prototype on seeded demo data. 77 backend tests, including integration tests against a migrated
  PostGIS schema in CI. Never deployed or load-tested.

## Engineering principles

- Execution over heuristics: a candidate is judged by running it.
- No metric without the checked-in evaluation harness that produced it.
- Security boundaries must be tested, not just configured.
- Every README documents what was not verified.

## Links

[Portfolio](https://johnnikhil77.github.io/John-nikhil-portfolio/)
