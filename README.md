# oag-witness

**License: GNU Affero General Public License v3.0 or later.**

`oag-witness` is the top-layer witness, emergency-broadcast, and human-rights evidence network for the Open Agent Graph (OAG).

It connects people, devices, sensors, legacy media, communication systems, and independent organizations so that a witness event can be captured, signed, preserved, corroborated, and broadcast through the available OAG layers.

## Purpose

OAG Witness is designed for:

- live emergency broadcasts started by a physical device button;
- documentation of human-rights violations, including forced labor and slavery;
- emergency communication when ordinary infrastructure is unavailable;
- preservation of original evidence and chain of custody;
- community-operated, distributed witnessing rather than dependence on one platform or operator;
- routing observations through OAG's event, provenance, replication, mesh, corroboration, and transport layers.

It is a witnessing and protection network—not an unrestricted population-surveillance system.

## Top-layer position

OAG Witness is the latest layer above the existing OAG stack. A capture may begin at any lawful device or media source, become a signed witness event, and pass through the available OAG core layers:

```text
capture device or legacy media
        ↓
Witness Capture Adapter
        ↓
signed witness envelope
        ↓
OAG event, evidence, provenance, and replication layers
        ↓
oag-mesh federation and corroboration
        ↓
available communication carriers and relays
        ↓
public emergency broadcast and/or protected evidence archive
```

"Through all core layers" means composable integration. It does not mean every sensitive submission is automatically made public or blindly flooded to every participant.

## Capture sources

The protocol is intentionally media- and device-agnostic. Inputs may include:

- drone footage;
- spherical or panoramic cameras carried by drones or other lawful platforms;
- satellite and space-platform imagery or telemetry;
- body cameras and wearable or necklace devices;
- phones and tablets;
- radio and audio recorders;
- fixed, vehicle, environmental, and industrial sensors;
- live streams and delayed uploads;
- digitized VHS, tape, and other historical archives;
- radio-reflection observations, passive radar, moonbounce, meteor scatter, ionospheric reflection, troposcatter, and terrain-reflection systems;
- other future capture devices that can produce an adapter-compliant record.

The protocol can preserve where material came from without requiring every device class to use the same hardware or network.

## Physical broadcast devices

A witness device may provide a guarded physical **broadcast button**. Activation creates a signed broadcast intent and can begin live audio, video, sensor, or data transmission through available carriers.

A device may support:

- visible, tactile, or silent activation modes;
- countdown, vibration, or light confirmation;
- microphone, camera, location, and environmental sensors;
- offline recording and store-and-forward delivery;
- cellular, Wi-Fi, radio, satellite, mesh, and other available links;
- device identity and cryptographic signing;
- battery and network status;
- configurable cancellation and accidental-activation protection;
- optional location precision reduction or delayed disclosure;
- secure key storage and tamper evidence.

OAG Witness may ingest media produced by drones, spacecraft, wearables, phones, or digitized VHS. It does not define or enable hazardous launch systems or weaponized delivery methods. A device may be mobile or deployed, but capture and deployment must remain lawful and safety-preserving.

## Radio reflection

Radio reflection is both a possible observation source and, where available, a communication path. A capture adapter may record passive radio reflection, active radar returns, moonbounce, meteor scatter, ionospheric reflection, troposcatter, or terrain reflection.

A radio observation is evidence with uncertainty—not automatic proof. Raw signal material, calibration, processing, clock uncertainty, and alternative explanations must remain available for review.

## Two planes

### Emergency broadcast plane

Distributes actionable warnings, requests for help, live updates, and public information over available paths. It should prioritize reach, accessibility, resilience, and clear claim status.

### Protected evidence plane

Preserves sensitive reports, media, identities, and metadata under restricted access, encryption, retention policy, and controlled disclosure. Acceptance, replication, or corroboration must not automatically make protected material public.

## Safety boundaries

- No covert population surveillance or generalized person-tracking.
- No automatic facial recognition or identity resolution as a default capability.
- No unrestricted public location feeds.
- No automatic publication of a witness's identity or precise location.
- Witness, victim, journalist, and bystander safety takes priority over completeness.
- Reported, observed, corroborated, verified, inferred, and unknown claims remain distinct.
- Conflicting evidence is retained rather than silently erased.
- Operators and communities can inspect, export, leave, replace, and fork the system.

## Status

**Proposed architecture / initial repository.** This repository does not yet claim a production-ready emergency or evidence service. The detailed protocol direction is in [`SPEC.md`](SPEC.md).

## License

GNU Affero General Public License v3.0 or later — see [`LICENSE`](LICENSE).
