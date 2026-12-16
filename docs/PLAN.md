# cellnode: project plan

Status: **FROZEN** on 2026-12-16. Changes need the owner's agreement. Open items (section 8) are settled in Phase 0.

## 1. Product

A battery-powered cellular **tank level monitor** that reports to a cloud service.

Later variants: mains powered with pump control, then private-car telemetry.

## 2. Plans and pricing in software

No prices, costs or margins are stored in this repo.

- Prices live in the cloud database, edited by an administrator, never in code or committed config.
- Each price has a plan, currency, amount and `effective_from` time. Old rows are kept, not overwritten.
- Each subscription records the price it was sold at, so a new price applies only to new sales and renewals.
- Every price change is logged with who made it.

## Repos and protocols (decided)

| Repo | Visibility | Contents |
|---|---|---|
| `cellnode` | public | Device firmware, hardware design, this plan |
| `cellnode-cloud` | private | LwM2M server, dashboard, billing, provisioning |

| Layer | Version 1 | Later |
|---|---|---|
| DTLS | 1.2 with Connection ID (RFC 9146), mbedTLS | 1.3 (RFC 9147) once a suitable library is chosen |
| LwM2M | 1.2.x (confirm the exact version; 2.0 not found as released) | 2.0 after publication |

- DTLS 1.3: mbedTLS does not support it yet (https://github.com/Mbed-TLS/mbedtls/issues/10982).
  wolfSSL does, but is GPLv3 or commercial; GPLv3 conflicts with locked, signed firmware on consumer devices.
- The DTLS session is saved across sleep and modem power-off, so a report needs no new handshake.
- The `iot` server is LwM2M 1.1.1 only (decision D1), and no Connection ID support was found in its
  DTLS adapter or tinydtls headers. `cellnode-cloud` needs both added.

## 3. Requirements for version 1

- Measure tank level and report it, with battery and signal strength, 4 times a day.
- Report sooner when the level crosses a low or high threshold.
- At least 2 years on one battery fit.
- Local setup page over Wi-Fi: starts on a button press, stops after 5 minutes idle. Sets Wi-Fi details only; no password.
- Cloud: device list, level history, threshold alerts, subscription state.
- Configuration changes and firmware updates are delivered at the next report.
- Per-device keys; DTLS on every cloud exchange; signed firmware and encrypted flash.
- Readings are stored and re-sent if there is no coverage.
- Installs on an existing tank without cutting or drilling, by one person, in 15 minutes.
- One main board and firmware for all sites. The sensor module (ultrasonic, radar or pressure) is chosen
  per site and selected by configuration.
- Firmware reports its version and supported object versions at registration.
- The server address and keys are settings; the device can register to any server that meets the published
  requirements (LwM2M 1.2.x, DTLS 1.2 with per-device key, published object definitions).
- A change of server is started by the owner; a factory reset restores the default server.

### Network (WAN) priority

Same order as the `iot` repo: **Ethernet, then Wi-Fi, then cellular.**

- At each report, use the first link that reaches the server. A link that is up but cannot reach it counts
  as failed, and the next one is tried.
- Cellular is powered only when both others are unavailable or fail.
- Ethernet and Wi-Fi are tried with short time limits, to protect the battery. Unconfigured links are skipped.
- Wi-Fi network details are entered on the local setup page.
- Ethernet needs its own controller (SPI, W5500 class on ESP32-C3/C6), powered off between reports.

## 4. Architecture

```
tank sensor -> ESP32-C3/C6 -> Ethernet | Wi-Fi | Cat-1 bis -> CoAP/DTLS (LwM2M) -> VPS: cellnode-cloud
                    |
             button -> Wi-Fi setup page
```

- **Firmware:** ESP-IDF, C++ core behind a hardware layer with ESP32 and Linux ports (the `esp-p2p-phone`
  layout), so most logic is tested in containers. Timestamps use `std::chrono`.
- **Power:** the modem and sensor supplies are switched off between reports; the ESP32 is in deep sleep.
- **Cloud:** start from the MIT-licensed `iot` LwM2M server, in the private repo. No per-device VPN.
- **Not portable from `iot`:** ACE, the Linux daemons, OpenVPN.

## License rules

**Nothing is used in a way that breaks its license.**

- Before any library, tool output, font, icon, footprint or sample code is added, record its name, version,
  license and source in `THIRD_PARTY.md`, read from the license file of that exact version.
- Allowed by default: MIT, BSD, Apache-2.0, or a dual license where one of these can be chosen.
- Anything else (GPL, LGPL, AGPL, EPL-only, non-commercial, registration or paid licenses) needs the
  owner's written approval first. Unlicensed code is not used.
- Keep required copyright and license notices in the source and ship them with the product.
- A release fails if a dependency is not listed.

| Candidate | License position (checked 2026-12-16 unless marked) |
|---|---|
| Anjay (current versions) | **Not used.** Non-commercial license; commercial use needs a separate one (https://github.com/AVSystem/Anjay/blob/master/LICENSE) |
| wolfSSL | Not used: GPL or commercial |
| `iot` code | MIT, the owner's; check third-party files before copying any |
| ESP-IDF, mbedTLS | Expected Apache-2.0 (mbedTLS dual with GPL-2.0); confirm from the files |
| Eclipse Wakaama | Expected EPL-2.0 or BSD-3 dual; confirm from the files |

## 5. Hardware candidates (chosen in Phase 0)

| Part | Candidate |
|---|---|
| Microcontroller | ESP32-C3 or C6 module (pre-certified) |
| Modem | Cat-1 bis, EC800 or A7670 class (pre-certified, India bands) |
| SIM | M2M SIM, soldered or holder |
| Ethernet | SPI controller (W5500 class) with socket, power switched |
| Sensor | Plug-in module: ultrasonic or radar (plastic tanks), pressure (concrete tanks and sumps) |
| Battery | See below |
| Case | Weatherproof, for a rooftop |
| Board | Our own two or four layer PCB |

**Battery estimate (to be measured):** 4 reports of 30 s at 150 mA is 5 mAh a day; sleep at 30 µA adds
0.7 mAh. Two years is about **4,200 mAh**, or about 6,000 mAh with a 30% reserve. **One 2600 mAh cell is not
enough.** Options: two larger cells, a primary lithium cell with a capacitor for transmit peaks, or fewer
reports. Threshold reports and sensor current add to this.

## 6. Phases

Each phase starts only when the previous one passes its test.

| # | Work | Passes when |
|---|---|---|
| 0 | Demand check, supplier quotes, SIM and certification answers | Demand and unit cost meet the targets agreed privately |
| 1 | Bench prototype from dev boards: sensor, modem, DTLS with Connection ID to the server, sleep; choose the LwM2M client library and check its license; try all three links and failover | A reading reaches the server after deep sleep with no new handshake, even after an address change; measured energy per report fits the 2-year budget |
| 2 | Firmware: core, setup page, store and re-send, signed updates | Container tests pass; a 2-week unattended run loses no readings; an interrupted update recovers |
| 3 | Cloud: dashboard, alerts, subscription state, provisioning | A new device goes from box to dashboard without code changes |
| 4 | Own PCB and case | Sleep current and RF checked on the real board; survives water and heat tests |
| 5 | Pilot: 10 to 20 devices at 2 or 3 sites, 1 month or more | Level accuracy and delivery rate meet targets set in Phase 1 |
| 6 | Certification and first batch | Approvals in hand; production test passes |

## 7. Risks

| Risk | Response |
|---|---|
| Weak signal at the tank, especially underground | Survey sites in Phase 0; external antenna option |
| Ultrasonic sensor fails from condensation | Try the sensor types in Phase 1 |
| Radar does not read reliably through a lid, costs too much, or its license is unsuitable | Test, quote and check the license before committing; ultrasonic in an existing opening otherwise |
| Battery life short of 2 years | Measure in Phase 1; bigger battery or fewer reports |
| Certification delay or cost | Check in Phase 0; use pre-certified modules |
| Heat on a rooftop damages the battery | Choose chemistry and case for it |
| Saved DTLS session cannot be restored after sleep | Prove it in Phase 1 before other firmware work |
| `iot` server needs major change for LwM2M 1.2 and Connection ID | Size it in Phase 1 |

## 8. Open items for Phase 0

- Do 4 reports a day and a 2-year battery match what buyers need?
- Which approvals apply (TEC MTCTE, WPC, BIS)?

## 9. Repos

`cellnode` (public, Apache-2.0) and `cellnode-cloud` (private).

## 10. Sources

- TEC IoT requirements: https://www.tec.gov.in/internet-of-things-iot
- Certification overview: https://www.sunren.net/blog/iot-device-certification-india/
- M2M SIM registration: https://circuitdigest.com/articles/how-can-you-get-and-use-an-m2m-iot-sim-card-in-india
- KYC duties: https://www.airtel.in/m2m/
