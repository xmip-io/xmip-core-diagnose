# xmip-core-diagnose

Diagnosis: explaining why a running node, Journey or endpoint is in the state
it is — its connectivity, its name resolution, its certificates, whether a
firewall lets it be reached. An Operation by ADR-0025: it observes the path a
Message travels and never carries it.

It is the estate's one home for diagnosis (ADR-0058, amendments 2026-09-22
and 2026-11-28), and holds no code yet (open problem 238). Its first code
is decided: the capacity advice, what diagnosis says of a Stressed or
Exhausted leaf — the bottleneck, whether capacity helps at all and what
would relieve it — with observe's advice on a costly step or a backed-up
Receive Location moving here with it (ADR-0076 clauses 3 and 4); decided,
not built.

## What is not diagnosis

Each of these was read against the definition and stays where it is:

- The module probe in xmip-core-abi (`ModuleProbeFn`), behind
  `xmip probe`: the first rule of the
  module boundary's conformance suite, which checks a module, not a running
  node.
- A contract's `diagnostics`: its findings about content, which is
  validation.
- A Quest (ADR-0072, xmip-core-report): it probes configuration and data for
  a Report.
- A node's health and the evidence beneath a scope, and the monitoring
  role's record of a node that did not answer: observation of what a node
  published, which says what was seen and works out no cause.

## Build and test

```powershell
cargo test --package xmip-core-diagnose
```

No dependency yet; it builds only inside the estate, as every module does
(ADR-0016, amendment 2026-11-27).
