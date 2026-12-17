# John Nikhil

I build agent systems whose outputs are checked by execution, not by eyeballing: test-time search and
verifiable-reward RL over sandboxed code. Mumbai. <!-- add: degree, year, grad date -->

---

### Current work

**[ak-swarm](https://github.com/johnnikhil77/ak-swarm)**: MCTS (PUCT) and Best-of-N search plus GRPO over a
hardened Docker sandbox, for repairing code and optimising GPU kernels.
- Two-stage reward-hacking defence: static AST/diff scan before execution, runtime re-checks after
  (randomised inputs, alias/mutation detection, nonce-tagged results). Speedup only counts at 100% correctness.
- Sandbox: `--network none`, read-only root, `cap-drop ALL`, uid 65534, pids/mem limits, `noexec` tmpfs.
- GRPO from scratch: group-normalised advantages, clipped surrogate, k3 KL to the LoRA-disabled base.
- Status: <!-- replace with ONE real number, e.g. "pass@8 on N tasks: X% → Y% after search, Qwen2.5-Coder-1.5B, 1×L4" -->

**[vaynex](https://github.com/johnnikhil77/vaynex)**: event → dependency graph → cascading-risk →
LLM recommendation pipeline for infrastructure operators, with a human decision gate and an append-only audit
trail. FastAPI modular monolith, PostgreSQL/Alembic, Next.js.

<!-- Only add this block once there is code in the repo:
**[<embodied-repo>](...)**: <one line, one number>
-->

### How I build

- Untrusted code never runs in the orchestrator.
- No number without the harness that produced it, checked into the repo.
- Every README says what was **not** verified.

### Writing

<!-- 1–2 posts. Strongest candidate: "Reward hacking I caught in a kernel-optimisation RL loop, and how". -->

---

[portfolio](https://johnnikhil77.github.io/John-nikhil-portfolio/) · <!-- email --> · <!-- linkedin / x -->
