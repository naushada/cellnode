# 005: Button, indicator and local setup page

Status: **Refinement** · 2026-12-16

## 1. Scope

What a person at the device can see and do with a button, an indicator light and a phone. The setup network
and its rules are WEB-01 to WEB-06 (spec 002), and file upload is UPD-14 to UPD-18 (spec 004).

Verification: **T** automated test, **B** bench test, **P** pilot site, **R** review.

## 2. Button and indicator

| ID | Requirement | Verify |
|---|---|---|
| BTN-01 | A press under 3 s MUST start the setup network (WEB-01) and retry a refused cellular network (NET-06). | T, B |
| BTN-03 | A hold of 30 s, then release, MUST do a factory reset (IF-RST-01). | T, B |
| BTN-04 | The action MUST happen on release. A button held over 60 s MUST be ignored, so that a stuck button or water does nothing. | T |
| BTN-05 | The indicator MUST show each hold stage while the button is held, and then: network on, working, done, or failed. | T, B |
| BTN-06 | The indicator MUST be off at all other times. | B |

## 3. Using the page

| ID | Requirement | Verify |
|---|---|---|
| PAGE-01 | Joining the setup network SHOULD open the page by itself. A fixed address MUST also work. | B |
| PAGE-02 | The page MUST work in the phone's browser with no app and no internet, on current Android and iPhone. | B |
| PAGE-03 | The page MUST be readable on a small screen in sunlight. English first; other languages MUST be possible without a code change. | B, R |

## 4. Status and installation check

| ID | Requirement | Verify |
|---|---|---|
| PAGE-04 | The page MUST show serial, firmware version, battery, each tank's level and sensor distance, and any fault. | T |
| PAGE-05 | For each link it MUST show whether it works, its signal strength, when the server was last reached and, if it failed, why in plain words. | T, B |
| PAGE-06 | The installer MUST be able to measure now and send a report now, and see the result. | T, P |

## 5. Wi-Fi setup

| ID | Requirement | Verify |
|---|---|---|
| PAGE-07 | The page MUST list networks in range, and allow a hidden network's name to be typed. | T, B |
| PAGE-08 | It MUST support WPA2 and WPA3 personal networks on 2.4 GHz, and say that other kinds are not supported. | B |
| PAGE-09 | Saving MUST try the network and show success or the reason for failure without dropping the phone's connection, or show it when the phone rejoins. | B |
| PAGE-10 | The user MUST be able to remove the stored network. | T |
| PAGE-17 | The page MUST let the user declare that a new battery has been fitted (BAT-06). | T |

## 6. Safety

Anyone who can reach the device can press the button and read the password on the label.

| ID | Requirement | Verify |
|---|---|---|
| PAGE-11 | The page MUST be served only on the setup network, never on Ethernet or a joined Wi-Fi. | T |
| PAGE-12 | Only one phone MUST be able to connect at a time. | T |
| PAGE-13 | The setup network MUST stop 15 minutes *(provisional)* after it starts, even if in use, except during an upload or installation. | T |
| PAGE-14 | Requests from other web sites or for other host names MUST be refused. | T |
| PAGE-15 | Everything received, including network names found in a scan, MUST be length-checked and shown only as text. | T |
| PAGE-16 | Nothing on the page may change the server, keys, owner or tank settings, or show a stored password. | T |

Known limit: someone who has seen or photographed the label can join the setup network, or copy it with a
fake one. The page uses no further encryption beyond the Wi-Fi link.

## 7. Open items

1. Does a customer need to set the mobile network name (APN) here, for their own SIM?
2. Which languages for India.
3. Whether the installer should enter tank height here or only in the cloud (spec 003, open item 3).
4. Button and indicator parts that keep the case sealed.
