# OAG Witness Specification

**Status:** Proposed initial architecture  
**License:** GNU Affero General Public License v3.0 or later

## 1. Scope

OAG Witness is the top layer of the Open Agent Graph for device-triggered emergency broadcast and human-rights evidence preservation. It accepts observations from diverse devices and media, wraps them in signed witness envelopes, and routes them through available OAG core layers.

This specification describes the intended boundary and data flow. It does not claim that the mechanisms below are implemented.

## 2. Core flow

```text
physical button, device, sensor, radio, stream, or archive
        ↓
Capture Adapter
        ↓
Witness Envelope
        ↓
OAG signed event / evidence / provenance model
        ↓
local persistence and replication
        ↓
oag-mesh federation and corroboration
        ↓
available carriers and relays
        ↓
public broadcast, protected archive, or both
```

An event may continue operating during partial disconnection. Nodes should preserve the distinction between locally observed, remotely received, processed, corroborated, and publicly released material.

## 3. Device-triggered broadcast

A conforming witness device MAY expose a physical broadcast button. Activation MUST produce a signed broadcast intent containing, where available:

- device identifier or a privacy-preserving device alias;
- event identifier;
- activation time and clock uncertainty;
- capture capabilities;
- current network and battery status;
- operator-selected disclosure policy;
- a reference to the live media or recording session.

The device SHOULD provide protection against accidental activation while preserving a deliberate emergency mode. It MAY provide visible, tactile, audible, or silent confirmation according to the threat model. A device MUST have documented collection behavior and an operator-controlled disable or safe-fail path where technically possible.

## 4. Capture Adapter

A Capture Adapter converts a source into a canonical witness envelope without requiring all sources to use identical hardware.

Supported source classes include:

- drone, spherical, panoramic, fixed, vehicle, body, necklace, and wearable cameras;
- phones, tablets, and general-purpose computers;
- satellite and space-platform imagery, telemetry, and recorded observations;
- microphones, radio receivers, environmental sensors, and industrial sensors;
- live streams, delayed uploads, and store-and-forward bundles;
- digitized VHS, tape, and other historical media;
- passive or active radio-reflection observations.

The adapter MUST preserve the original bytes or a verifiable reference to them. Derived media MUST identify the transformation, tool, version, operator, and resulting hash.

## 5. Witness envelope

A witness envelope SHOULD contain:

- schema version;
- event identifier and parent/preceding event reference;
- source and device identifiers, with pseudonymous mode available;
- original content hash and media type;
- capture time, clock source, precision, and uncertainty;
- location, if supplied, with configurable precision and disclosure delay;
- capture mode: live, recorded, delayed, relayed, digitized, or derived;
- claim status: reported, observed, corroborated, verified, inferred, or unknown;
- chain-of-custody entries;
- encryption and access policy;
- redaction or transformation history;
- signatures and key-rotation/revocation references;
- safety classification and release policy.

A hash, signature, timestamp, or corroboration score is not by itself proof that the underlying claim is true.

## 6. OAG layer integration

OAG Witness is a top-layer consumer and producer of OAG events. It SHOULD integrate with the following capabilities where available:

1. device and edge adapters;
2. signed event envelopes and append-only event history;
3. evidence, assertions, disputes, retractions, and provenance;
4. local persistence, backup, and recovery;
5. peer replication and offline synchronization;
6. `oag-mesh` cross-cluster routing and independent corroboration;
7. resilient carriers including IP, radio, Reticulum, audio, satellite, and store-and-forward systems;
8. protected and public human-facing presentation surfaces.

No layer may silently change a protected submission into public material. Each transformation and disclosure decision must be represented as an explicit event or policy decision.

## 7. Broadcast modes

### 7.1 Live emergency broadcast

A device button can initiate a live stream or live event feed. The system SHOULD use multiple available paths, report delivery uncertainty, and continue local recording when transmission fails.

### 7.2 Delayed broadcast

Material can be held until a time, quorum, responder, or safety condition is met. Delayed release is a safety control, not evidence destruction.

### 7.3 Protected evidence submission

Sensitive media and metadata remain encrypted and access-restricted. Authorized investigators, trusted organizations, or the source may later release selected material.

### 7.4 Historical evidence import

VHS, tapes, files, and other legacy records can be digitized and imported. The system must distinguish original capture time from digitization time and document any gaps in provenance.

## 8. Radio reflection observations

A radio adapter MAY submit:

- passive radio-reflection detections;
- passive radar observations;
- active radar returns;
- moonbounce or Earth-Moon reflection;
- meteor-scatter paths;
- ionospheric, troposcatter, or terrain-reflection observations.

The envelope SHOULD include frequency, waveform, receiver, antenna, calibration, sample hash, processing method, estimated geometry, timing uncertainty, and plausible alternative explanations. A radio reflection alone MUST remain an observation with an uncertainty record unless independently corroborated.

## 9. Safety and privacy requirements

The system MUST be designed to reduce harm to witnesses, victims, journalists, responders, and bystanders.

Minimum requirements:

- encryption in transit and at rest for protected material;
- source pseudonyms and anonymous submission options where feasible;
- metadata minimization and configurable location fuzzing;
- access control, key revocation, and audit logs;
- controlled public release and emergency takedown/redaction policy;
- no default facial recognition, identity resolution, or population tracking;
- no unrestricted precise-location broadcast;
- rate limits, replay protection, storage bounds, and abuse resistance;
- preservation of conflicting reports and later corrections;
- clear operator, community, and source exit/export paths.

The network must not be designed to facilitate targeting, doxxing, retaliation, or weaponization. It may accept evidence from a device without defining hazardous deployment or launch mechanisms.

## 10. Claim-status vocabulary

Every public presentation SHOULD distinguish:

- **Reported:** someone submitted the claim;
- **Observed:** a source directly recorded an observation;
- **Corroborated:** independent evidence supports part of the claim;
- **Verified:** a defined review process established the stated verification level;
- **Inferred:** derived from evidence but not directly observed;
- **Unknown:** insufficient information;
- **Disputed:** materially conflicting evidence exists;
- **Retracted:** the source or authorized process withdrew the claim.

## 11. Time and ordering

Events MUST distinguish local capture time, receipt time, processing time, and publication time. Clock source, precision, drift, leap behavior, synchronization assumptions, and uncertainty must be retained. No timestamp alone proves global simultaneity or causal order.

## 12. Open questions

- Which existing OAG event type should be the first wire-compatible witness envelope?
- Which device key formats and rotation procedures should be supported first?
- How should live media be chunked, hashed, encrypted, and resumed across carriers?
- Which release policies are safe enough for an emergency default?
- What independent review process qualifies a claim as verified?
- How should communities govern retention, redaction, and evidence access?

## 13. Initial status

This is a proposed specification only. Implementation, device firmware, deployment, and production safety claims require separate evidence and review.
