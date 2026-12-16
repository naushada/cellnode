# Specifications

Design and implementation follow the specs.

1. Order: spec, then design, then code. Nothing is built without an **Approved** spec.
2. A change in behaviour changes the spec first.
3. Every requirement has an ID and a verification. IDs are never reused.
4. Design documents and tests cite requirement IDs. A release fails if an implemented requirement has no test.
5. **MUST**, **SHOULD** and **MAY** have their RFC 2119 meanings.
6. Status: Draft, Approved (tagged `spec-<number>-v<major>.<minor>`), or Replaced.
7. Values marked *(provisional)* may change after market checks or bench measurements.

| # | Spec | Status |
|---|---|---|
| 001 | [Device-to-cloud interface](001-device-cloud-interface.md) | Approved 1.1 |
| 002 | [Registration, ownership and configuration](002-registration-ownership-configuration.md) | Draft |
| 008 | [Mechanical and environmental](008-mechanical-environmental.md) | Draft |
