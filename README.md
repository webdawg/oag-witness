# oag-witness

**License: GNU Affero General Public License v3.0 or later.**

The top-layer witness, emergency broadcast, and human-rights evidence network for the Open Agent Graph (OAG).

`oag-witness` connects devices, people, services, and existing OAG layers so that an event can be captured, signed, preserved, corroborated, and broadcast across independently operated infrastructure. It is intended for emergency communication and documentation of human-rights violations—not for monitoring individuals, populations, or communications.

## Position in OAG

`oag-witness` is the latest layer above the existing OAG stack. It integrates with:

- device and sensor adapters at the edge;
- OAG signed events, assertions, evidence, provenance, and replication;
- `oag-mesh` for cross-cluster federation and corroboration;
- resilient transports such as `oag-listend`, Reticulum, HTTP, TCP, UDP, and store-and-forward carriers;
- human-readable, accessible emergency and evidence views.

A witness event enters at the device or human edge, is represented as an OAG event, and is routed through the available core layers. The layers may preserve, replicate, corroborate, redact, delay, or broadcast it according to explicit policy and the safety of affected people. “Through all layers” means composable protocol integration, not unconditional disclosure or blind flooding.

## Two planes

The system has two related but separate planes:

1. **Emergency broadcast plane** — distributes actionable public information, warnings, requests for help, and verified updates.
2. **Protected evidence plane** — stores sensitive reports and media with restricted access, provenance, chain of custody, and controlled disclosure.

A protected submission must never become public merely because it was accepted, replicated, corroborated, or technically routable.

## Foundational boundaries

- No covert population surveillance or generalized person-tracking.
- No automatic facial recognition, identity resolution, or unrestricted location feeds.
- Witness safety and source protection take priority over completeness.
- Reported, observed, corroborated, verified, inferred, and unknown claims remain distinct.
- Devices must have visible, documented collection behavior and an operator-controlled disable path.
- Sensitive metadata is minimized, encrypted, access-controlled, and optionally delayed or fuzzed.
- Conflicting evidence is preserved rather than silently resolved.
- Independent operators can inspect, export, leave, replace, and fork the system.

See [`SPEC.md`](SPEC.md), [`THREAT-MODEL.md`](THREAT-MODEL.md), and [`SAFETY.md`](SAFETY.md).

## Status

**Proposed architecture / initial repository.** This repository does not yet claim a production-ready emergency or evidence service.

## License

GNU Affero General Public License v3.0 or later — see [`LICENSE`](LICENSE).
