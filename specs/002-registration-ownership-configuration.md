# 002: Registration, ownership and configuration (device side)

Status: **Refinement** · 2026-12-16

## 1. Scope

What the device holds from the factory, how it first registers, who may change its server, and how settings
apply. Protocol details are in spec 001. Each server applies its own rules for accounts and ownership.

Verification: **T** automated test, **B** bench test, **R** review.

## 2. Factory data

| ID | Requirement | Verify |
|---|---|---|
| PRV-01 | Each device MUST get a unique serial, PSK identity and key, and a local setup password, written at manufacture. | T, R |
| PRV-02 | Factory data MUST also hold the default bootstrap server address and hardware calibration, and survive reset and update. | T |
| PRV-03 | Keys MUST be random per device, stored encrypted, never printed, logged or derived from the serial. | R, T |
| PRV-04 | The label MUST carry the serial, a claim code and the setup password. The claim code MUST NOT reveal the key. | R |
| PRV-05 | A device MUST NOT leave production until it has registered once with a test or production server. | R |

## 3. First registration

| ID | Requirement | Verify |
|---|---|---|
| REG-01 | On first power-up the device MUST bootstrap from the default address and store the server settings it receives. | T |
| REG-02 | The device MUST NOT hold or send any customer identifier. The server derives the customer from the device's identity. | T, R |
| REG-03 | An unclaimed device MUST behave normally, using default settings. | T |
| REG-04 | If the stored server cannot be reached for 7 days *(provisional)*, the device MUST try bootstrap again and keep the stored settings if that fails. | T |

## 4. Changing the server

| ID | Requirement | Verify |
|---|---|---|
| OWN-01 | The server address and keys MAY be changed only by the current server, or on the local setup page after a button press and the setup password. | T |
| OWN-02 | The new server MUST be tried first. If the device cannot register within 3 attempts, it MUST return to the previous server. | T |
| OWN-03 | A factory reset MUST restore the default server (spec 001, IF-RST-02). It does not release ownership at any server. | T |

## 5. Keys and rotation

The factory bootstrap key and a rotated bootstrap key have different PSK identities, because a server chooses
the key from the identity. The bootstrap server issues the separate device management key.

| ID | Requirement | Verify |
|---|---|---|
| KEY-01 | The device MUST accept a new bootstrap key or device management key only from the bootstrap server, in a bootstrap session. | T |
| KEY-02 | The device MUST keep the old key until a handshake with the new one succeeds, then delete the old one. | T |
| KEY-03 | A power failure at any point in rotation MUST leave at least one key the server accepts. | T, B |
| KEY-04 | The rotated bootstrap key MUST survive factory reset and firmware update. | T |
| KEY-05 | The device MUST use the rotated key, and fall back to the factory key only when it holds no working rotated key. | T |

## 6. Configuration

| ID | Requirement | Verify |
|---|---|---|
| CFG-01 | Read-only Lua files MUST define every setting with its default, type and range. | T |
| CFG-02 | A stored change MUST take priority over the default. | T |
| CFG-03 | A file or write with an unknown key, wrong type or value out of range MUST be rejected whole, keeping the old settings. | T |
| CFG-04 | A power failure during a change MUST leave either the old or the new settings. | T, B |
| CFG-05 | A setting changed both locally and by the server takes the latest change, and the device MUST report the value in use. | T |
| CFG-06 | A firmware update MUST keep stored settings, and ignore any it no longer knows. | T |

## 7. Open items

1. What may be changed on the local setup page (spec 5).
2. How factory data is written and who holds the key records at the manufacturer.
