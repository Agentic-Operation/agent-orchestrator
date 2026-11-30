# agent-orchestrator

Swarm/hierarchical control plane: loads Spec-443 §6.4 topology, validates members against Agent-Registry cards, wires Spec-444 §4 protocol handlers (a2a_jsonrpc/rep/wo_a/mcp), pub/sub coordination variables, conditional sensitivity signals, per-agent autonomy + individual/mesh-level outcome tracking.\n\nRun: `python src/orchestrator.py --port 8093 --registry http://localhost:8080`

Spec repos: agent-profile-management (Spec-443) · agent-bootstrap-management (Spec-444) · agent-discovery-card (Spec-445) · docs: agent-standard-docs · conformance: agent-conformance
License: Apache-2.0

## Trust model alignment

Trust in Agentic Operations is a contextual, time-bounded, evidence-dependent and revocable decision — not a permanent property of an agent. This control plane implements the **Authority and Delegation** aspect of the [Agentic Operations Trust Model](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md): it loads Spec-443 §6.4 topology and coordinates work across the delegation chain `Principal → Orchestrator → Specialist → Executor`. Topology membership and coordination metadata do not grant permission; authority must narrow — never widen — as it moves down the hierarchy. Binding invariant: **Monotonic Delegation**.

![The AgenticOps Trust Decision Loop](https://raw.githubusercontent.com/Agentic-Operation/.github/main/profile/assets/trust-model-figure-2.png)

*The AgenticOps Trust Decision Loop (source v1.0.0) — the runtime contextual-trust and containment loop that coordinated agents participate in. Org-level definition: the [trust model section of the organization profile](https://github.com/Agentic-Operation#the-agentic-operations-trust-model) · [AO-TM-001](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md).*
