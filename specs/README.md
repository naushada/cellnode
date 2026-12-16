# Specifications

Design and implementation follow the specs.

We are in the **spec phase**. Specs have no version numbers or tags; git history records changes.

1. Order: spec, then design, then code. Nothing is built before the spec phase ends.
2. A change in behaviour changes the spec first.
3. Every requirement has an ID and a verification. IDs are never reused.
4. Design documents and tests cite requirement IDs. A release fails if an implemented requirement has no test.
5. **MUST**, **SHOULD** and **MAY** have their RFC 2119 meanings.
6. Status is **Refinement** until the owner ends the spec phase. Then each spec becomes version 1.0, is tagged,
   and later changes are versioned.
7. Values marked *(provisional)* may change after market checks or bench measurements.

| # | Spec | Status |
|---|---|---|
| 001 | [Device-to-cloud interface](001-device-cloud-interface.md) | Refinement |
| 002 | [Registration, ownership and configuration](002-registration-ownership-configuration.md) | Refinement |
| 003 | [Measurement, reporting, power and network](003-measurement-power-network.md) | Refinement |
| 004 | [Security, keys and firmware update](004-security-keys-firmware-update.md) | Refinement |
| 005 | [Button, indicator and local setup page](005-local-setup-page.md) | Refinement |
| 008 | [Mechanical and environmental](008-mechanical-environmental.md) | Refinement |
