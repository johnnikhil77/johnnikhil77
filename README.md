John Nikhil

Agentic AI Systems Engineer — Execution-verified agents, test-time compute scaling, and verifiable-reward RL (RLVR).
I build agent systems whose outputs are verified by deterministic execution rather than human eyeballing: test-time tree search and reinforcement learning with verifiable rewards over isolated, sandboxed code.

Core Systems & Research Focus

• Execution-Verified Sandboxing: Ephemeral container orchestration with strict privilege isolation (--network none, --cap-drop ALL, unprivileged UID 65534, read-only rootfs, and noexec /tmp mounts) for untrusted LLM code and GPU kernel evaluation.
• Two-Stage Anti-Reward-Hacking Defense:
	• Pre-execution: Static AST and diff inspection to block test-suite tampering, reflection exploits, and forbidden syscalls.
	• Post-execution: Randomized property-based test generation, input mutation/aliasing checks, and cryptographic nonce-tagged execution traces.
• Test-Time Compute & RLVR Post-Training: Compiler- and profiler-guided search (Best-of-N and PUCT/MCTS) paired with k₃ KL-regularized Group Relative Policy Optimization (GRPO) driven by binary correctness and hardware speedup rewards.

Flagship Systems


ak-swarm — Distributed SWE & GPU-Kernel Optimization Engine

Autonomous code-generation and Triton/CUDA kernel optimization engine combining isolated execution sandboxes, profiler-in-the-loop tree search, and asynchronous GRPO post-training.
• Architecture: Isolated execution worker pool + static AST/nonce verifier + test-time search orchestrator + GRPO training loop + telemetry harness.
• Status: Sandbox execution engine, two-stage AST/nonce verifier, and Best-of-N evaluation harness active; asynchronous GRPO post-training loop under validation.

vaynex — Deterministic Agentic Orchestration & Verification Runtime

Fault-tolerant execution runtime enforcing strict schema validation, deterministic tool-call replay, and bounded failure recovery for multi-step autonomous workflows.
• Status: Core state-machine runtime and deterministic evaluation suite active.

geonexus — Spatial & Telemetry Data Pipeline

High-throughput ingestion, indexing, and structured query engine for multi-source spatial and telemetry streams.
• Status: Core ingestion pipeline and query interface active.

Engineering Principles

1. No metric without its harness: Every reported benchmark or speedup is accompanied by the exact evaluation script, seed, and hardware config checked into the repository.
2. Explicit verification boundaries: Every repository README.md documents both what has been deterministically verified and what remains untested or out of scope.
3. Security before autonomy: Untrusted model outputs never touch host networks, credentials, or mutable test harnesses.

Links

• Portfolio & Technical Notes: https://your-portfolio-domain.com (Replace with your single live portfolio URL)
• GitHub: @johnnikhil77
