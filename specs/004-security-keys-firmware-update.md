# 004: Security, keys and firmware update

Status: **Refinement** · 2026-12-16

## 1. Scope

How the device protects its keys and data, what software it will run, and how that software is updated.
Transport security is in spec 001, factory data and key rotation in spec 002.

References: LwM2M Firmware Update object (5), RFC 7959 (block-wise), ESP-IDF Secure Boot v2, flash encryption
and OTA.

Verification: **T** automated test, **I** interoperability test, **B** bench test, **R** review.

## 2. What is protected

The device is on a roof or wall that others can reach, and the firmware source is public. Security MUST NOT
depend on the source or the design being secret.

| Protect | Against |
|---|---|
| Device keys and Wi-Fi password | Reading them from a stolen or opened device |
| Firmware | Running software we did not release |
| Readings and commands | Being read or changed on any network, including the modem link |
| Other devices | Anything taken from one device being usable against another |

Out of scope: laboratory attacks on the chip, radio jamming, and false readings made by tampering with the
sensor or tank.

## 3. Device protection

| ID | Requirement | Verify |
|---|---|---|
| SEC-01 | A production device MUST start only firmware and bootloader signed by our release keys (secure boot). | B |
| SEC-02 | Flash encryption MUST be on in production, in release mode, with a key unique to each chip. | B |
| SEC-03 | Device keys, Wi-Fi password, saved sessions and stored readings MUST be encrypted in flash. | B, R |
| SEC-04 | Debug access (JTAG) and download mode that can read or write unprotected flash MUST be disabled in production. | B |
| SEC-05 | SEC-01 to SEC-04 MUST be set before the production registration (PRV-05), and checked on every unit. | T, R |
| SEC-06 | DTLS MUST end in the microcontroller. The modem and Ethernet controller only carry encrypted data. | R, T |
| SEC-07 | Keys, passwords and session secrets MUST NOT appear in logs, crash data or any LwM2M read. | T, R |
| SEC-08 | No production device may hold a secret or password shared with other devices, or a remote shell. | R |
| SEC-09 | The device MUST listen on a WAN link only for its configured servers. No other service is open. | T |
| SEC-10 | Random numbers for keys and DTLS MUST come from a hardware source that is active when they are drawn. | R, B |
| SEC-11 | The locks in SEC-01, SEC-02 and SEC-04 apply to production only. Development boards MUST stay reflashable over USB, and the build MUST offer a separate unlocked flavor that never burns eFuses. | R, B |

## 4. Release signing keys

| ID | Requirement | Verify |
|---|---|---|
| SGN-01 | Private signing keys MUST NOT be in any repository, build server image or cloud service. | R |
| SGN-02 | Every production device MUST trust a current key and at least one spare, so a key can be replaced in the field. | B, R |
| SGN-03 | Spare keys MUST be kept offline, apart from the current key, with a backup of each. | R |
| SGN-04 | A key that is lost or exposed MUST be revocable by a signed update, without returning the device. | B |
| SGN-05 | Development boards MUST use separate keys. A production device MUST NOT run development builds. | T, R |
| SGN-06 | Every release MUST be recorded with version, hardware versions, image digest, signing key and date. | R |

## 5. Firmware update

| ID | Requirement | Verify |
|---|---|---|
| UPD-01 | Updates MUST use the LwM2M Firmware Update object, and report state and result on it. | T, I |
| UPD-02 | The device MUST accept a package written to it, and a `coaps` package address on its management server. | T, I |
| UPD-03 | An interrupted download MUST continue from the last stored block after sleep or restart when fetched by address. | T, B |
| UPD-04 | The device MUST check signature, digest and hardware version before installing, and reject a failed image with the matching result code. | T |
| UPD-05 | The new image MUST be written beside the running one. A power failure at any point MUST leave a working image. | T, B |
| UPD-06 | An image delivered by a server MUST register with it within 24 hours *(provisional)* before it is kept. Otherwise, or if it keeps crashing, the device MUST return to the previous image. | T, B |
| UPD-07 | Stored settings, keys and unsent readings MUST survive both an update and a return to the previous image. | T |
| UPD-08 | A device MUST refuse an image older than its security level. The level rises only for security fixes, and only after the new image is kept. | T, B |
| UPD-09 | A battery device MUST NOT start a download or installation below 30 percent battery *(provisional)*, and MUST report why. | T |
| UPD-10 | Measurement, threshold checks and reports MUST continue during a download. | T |
| UPD-11 | An update MUST NOT change settings, the server or the owner. | T |

A third-party server can deliver updates, but the device installs only images signed by us.

### Local upload

For a unit that cannot reach its server. The local setup page is described in spec 002.

| ID | Requirement | Verify |
|---|---|---|
| UPD-14 | The local setup page MUST accept a firmware file, and apply the same checks and safe installation as a server update (UPD-04, UPD-05, UPD-07 to UPD-09, UPD-11). | T, B |
| UPD-15 | A local upload MUST NOT install an image older than the running one. | T |
| UPD-16 | A locally uploaded image MUST be kept only after it starts, runs the setup page and takes a measurement, or detects a sensor fault, without crashing; a server connection is not required. Otherwise the device MUST return to the previous image. | T, B |
| UPD-17 | The page MUST show the running version and the result of an upload. The setup network MUST NOT stop for being idle during an upload or installation. | T |
| UPD-18 | The device MUST report the new version and that it was uploaded locally when it next reaches the server. | T |
| UPD-19 | Until a locally uploaded image has reached the server, the setup page MUST offer a return to the previous image, and the security level (UPD-08) MUST NOT rise. This return is the exception to UPD-15. | T, B |

## 6. Energy and data

| ID | Requirement | Verify |
|---|---|---|
| UPD-12 | Energy and mobile data used by one full update MUST be measured for each release. | B |
| UPD-13 | One update over cellular MUST use no more than the energy of 7 days of normal running *(provisional)*. | B |

## 7. Open items

1. Chip choice sets the signature type and number of trusted keys. Confirm secure boot, flash encryption and
   revocation on the exact chip revision.
2. How many security-level steps the chip allows over its life.
3. Flash size for two images, stored readings and settings.
4. Whether the modem's own firmware needs updating in the field, and how.
5. Mobile data allowed by the SIM plan for updates.
6. Downloads from a separate file server.
7. Who holds the signing keys, and what happens if that person is unavailable.
