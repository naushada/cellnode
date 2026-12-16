# 001: Device-to-cloud interface

Status: **Refinement** · 2026-12-16

## 1. Scope

The contract between a cellnode device and any server it registers to, ours or a third party's. Claiming,
ownership and settings layers are in spec 002; power and network choice in 003; keys and firmware signing
in 004.

References: RFC 7252 (CoAP), RFC 7959 (block-wise), RFC 6347 (DTLS 1.2), RFC 9146 (Connection ID),
RFC 8428 (SenML), OMA LwM2M 1.1.1 Core and Transport, and the OMA object registry.

Verification: **T** automated test, **I** interoperability test against Eclipse Leshan, **B** bench
measurement, **R** review.

## 2. Security layer

| ID | Requirement | Verify |
|---|---|---|
| IF-SEC-01 | All exchanges MUST use CoAP over DTLS 1.2 on UDP (default port 5684). Unencrypted CoAP MUST NOT be accepted or sent. | T, I |
| IF-SEC-02 | Each device MUST have its own pre-shared key of at least 128 random bits and its own PSK identity. | T, R |
| IF-SEC-03 | Device and server MUST support `TLS_PSK_WITH_AES_128_CCM_8` and `TLS_PSK_WITH_AES_128_GCM_SHA256`. | T, I |
| IF-SEC-04 | The device MUST offer the Connection ID extension. | T, I |
| IF-SEC-05 | If the server accepts it, the device MUST keep the session across sleep and modem power-off and resume sending without a handshake. | T, B |
| IF-SEC-06 | If the server does not support Connection ID, or the saved session fails, the device MUST make a new handshake and carry on. | T, I |
| IF-SEC-07 | The server MUST bind the endpoint name to the PSK identity and reject a registration that uses another device's name. | T |
| IF-SEC-08 | The server MUST NOT move a session to a new address until a record from it passes authentication and replay checks (RFC 9146 section 6). | T |
| IF-SEC-09 | Device and server MUST never use a DTLS sequence number twice with the same keys, including after a power loss, restart or restore of a saved session. If this cannot be assured, they MUST make a new handshake. | T, B |
| IF-SEC-10 | If the server does not answer over a saved session, the device MUST try one new handshake on the same link before treating the link as failed. | T |

## 3. Registration

| ID | Requirement | Verify |
|---|---|---|
| IF-REG-01 | The device MUST register with `lwm2m=1.1`, its serial as endpoint name, UDP binding, and queue mode when on battery. A mains-powered device MUST register without queue mode. | T, I |
| IF-REG-02 | The registration MUST list every object instance, with the object version where it is not 1.0. | T, I |
| IF-REG-03 | The device MUST report firmware version (`/3/0/3`), model (`/3/0/1`) and hardware version (`/3/0/18`). | T, I |
| IF-REG-04 | The registration lifetime (`/1/0/1`) MUST be settable by the server, from 900 to 604800 s, default 86400 s *(provisional)*. The device MUST send an Update at each wake and register again if the server no longer knows it. | T |
| IF-REG-05 | The device MUST support the LwM2M Bootstrap interface and direct server settings. | T, I |
| IF-REG-06 | After sending, a battery-powered device MUST stay awake to receive requests for 10 s *(provisional)* after the last message. | T, B |
| IF-REG-07 | The server MUST queue requests for a sleeping device and deliver them while it is awake. | T |

## 4. Objects

| Object | Use | Resources |
|---|---|---|
| 0 Security, 1 Server (1.1) | Server address, keys, lifetime | As the LwM2M core requires |
| 3 Device (1.3) | Identity and health | 1, 3, 18 identity; 9 battery %; 7 voltage; 13 current time; plus mandatory 4, 11, 16 |
| 4 Connectivity Monitoring (1.3) | Link in use | 0 bearer; 1 available; 2 signal dBm; 4 IP address |
| 5 Firmware Update (1.2) | Updates | See spec 004 |
| 3435 Filling level (2.0) | Tank level | 1 height cm; 2 fill percent; 3 level cm; 4, 6 high and low thresholds; 5 full; 7 empty |
| cellnode Settings (custom) | Settings with no standard object | See section 9 |

| ID | Requirement | Verify |
|---|---|---|
| IF-OBJ-01 | The device MUST implement the mandatory resources of each object it reports, as published in the OMA registry. | T, I |
| IF-OBJ-02 | Network bearer MUST reflect the link actually used: cellular, Wi-Fi or Ethernet. | T, B |
| IF-OBJ-03 | Writing a value out of range MUST return 4.00 and leave the old value. | T |
| IF-OBJ-04 | Writable settings MUST survive restart, battery change and firmware update. | T |
| IF-OBJ-05 | Each tank MUST be its own Filling level instance, with its own height and thresholds. An instance number stays with the same sensor input across restarts and updates. | T |
| IF-OBJ-06 | The device MUST list only instances that have a sensor configured, and register again when that changes. | T |
| IF-OBJ-07 | Server and web UI MUST handle any number of instances, and keep readings and alerts separate for each. | T |
| IF-OBJ-08 | A report MUST hold the readings of all instances in one message where it fits. | T, B |
| IF-OBJ-09 | Our server MUST identify each tank by its own ID, linked to a device serial and instance, so that a device can be replaced without losing the tank's name, settings or history. | T |
| IF-OBJ-10 | The objects and reports MUST be the same for every sensor type. The server MUST NOT need to know the sensor type to read a level. | T |

## 5. Readings

| ID | Requirement | Verify |
|---|---|---|
| IF-DAT-01 | Readings MUST be sent with the LwM2M Send operation as SenML CBOR. | T, I |
| IF-DAT-02 | Each report MUST hold fill percent, level, battery, signal and the time of measurement. | T |
| IF-DAT-03 | In on-change mode (the default) the device reports when the level changes by the change amount, and at least every 21600 s. In periodic mode it reports every report interval. Scheduled reports are offset randomly so devices do not report together. | T |
| IF-DAT-04 | The device MUST also report when the level crosses the high or low threshold. | T |
| IF-DAT-05 | A reading not acknowledged by the server MUST be kept and sent later, oldest first, with its original time. | T |
| IF-DAT-06 | The device MUST hold at least 7 days of unsent scheduled readings at intervals of 1800 s or more, and 24 hours at shorter ones *(provisional)*, dropping the oldest first. | T |
| IF-DAT-07 | Our server MUST set device time through `/3/0/13` at registration. A reading taken before time is set MUST be sent with its true time once time is set, or marked as of unknown age if that cannot be worked out. | T |
| IF-DAT-08 | Every reading MUST carry an identity that stays the same when it is sent again, and the server MUST store it only once. | T |
| IF-DAT-09 | The device MUST detect a missing or faulty sensor, report it as a fault, and not send a level for it. | T, B |

## 6. Failures

| ID | Requirement | Verify |
|---|---|---|
| IF-ERR-01 | After a failed exchange the device MUST wait longer each time, with random delay, up to the longest retry wait setting. A network that refuses the device is covered in spec 003. | T |
| IF-ERR-02 | Failures MUST NOT stop measurement or threshold checks. | T |
| IF-ERR-03 | No server response may leave the device permanently unable to reach a server. A factory reset to the default server MUST always work. | T, R |

## 7. Versions and compatibility

| ID | Requirement | Verify |
|---|---|---|
| IF-VER-01 | A released object or resource number MUST NOT be reused or redefined. | R |
| IF-VER-02 | A changed object MUST get a new object version. | R |
| IF-VER-03 | Server and device MUST ignore unknown optional items and keep working. | T |
| IF-VER-04 | Our server MUST work with every released firmware version. | T |
| IF-VER-05 | The firmware update path MUST stay compatible across all versions. | T |

## 8. Third-party servers

A server qualifies if it meets section 2 (Connection ID SHOULD be supported; without it battery life is
shorter), registration with queue mode, Send with SenML CBOR, and the objects in section 4.

| ID | Requirement | Verify |
|---|---|---|
| IF-3RD-01 | Server address and keys MUST be settings, never fixed in the firmware. | T, R |
| IF-3RD-02 | Changing the server MUST need the owner's authority (spec 002). A factory reset restores the default server. | T |
| IF-3RD-03 | Every firmware release MUST pass the interoperability tests against Eclipse Leshan. | I |

## 9. Settings and sleep

Custom object **cellnode Settings**, single instance. Server and Security objects serve one LwM2M server at a time. Its ID is assigned by OMA registration before release;
its definition is published so third-party servers can use it.

| Resource | Name | Access | Type | Default and range *(provisional)* |
|---|---|---|---|---|
| 0 | Report interval (periodic mode) | RW | Integer, s | 1800; one of 60, 300, 1800, 3600, 21600. 60 and 300 on mains only |
| 1 | Awake window | RW | Integer, s | 10; 5 to 120 |
| 2 | Longest retry wait | RW | Integer, s | 21600; 900 to 86400 |
| 3 | Sensor type, one value per sensor input | RW | Integer, multiple | 0 none; 1 ultrasonic; 2 radar; 3 pressure |
| 4 | Setup network name | RW | String | `cellnode-<serial>`; 1 to 32 bytes |
| 5 | Setup network password | W | String | factory setup password; 8 to 63 characters |
| 6 | Measure interval | RW | Integer, s | 900; 60 to 21600 |
| 7 | Report mode | RW | Integer | 0 on-change (default); 1 periodic |
| 8 | Change amount (on-change mode) | RW | Integer, percent of tank height | 10; 1 to 50 |
| 9 | Mounting offset, one value per sensor input | RW | Integer, multiple, cm | 0; 0 to 1000 |

| ID | Requirement | Verify |
|---|---|---|
| IF-SET-01 | The device MUST implement this object. A server without it MUST still receive reports at the default interval. | T, I |
| IF-SET-02 | Between contacts a battery-powered device MUST keep every WAN link off. | T, B |
| IF-SET-03 | The device MUST make contact after the report interval or 90% of the lifetime, whichever is shorter. | T |
| IF-SET-04 | A threshold crossing (IF-DAT-04) MUST wake the link before the next contact is due. | T, B |
| IF-SET-05 | A changed lifetime or interval MUST take effect before the device sleeps again, and the server is told the new lifetime in an Update. | T |
| IF-SET-06 | A mains-powered device MUST stay reachable, sending keep-alives often enough that the server can send to it at any time. It MUST report its power source in `/3/0/6`, and a change of source MUST update the registration mode. | T, B |
| IF-SET-07 | A battery device MUST reject a report interval of 60 or 300 s with 4.00. | T |
| IF-SET-08 | A mains device that changes to battery with such an interval MUST use 1800 s, keep the stored setting, and report the value in use. | T |
| IF-SET-09 | A battery device MUST reject a measure interval under 300 s and a lifetime under 21600 s *(provisional)* with 4.00. | T |
| IF-SET-10 | In on-change mode the report interval used by IF-SET-03 is 21600 s. | T |

## 10. Command queue (our server)

Settings and commands for a sleeping device wait at the server.

| ID | Requirement | Verify |
|---|---|---|
| IF-QUE-01 | A command for a sleeping device MUST be stored and shown as **Queued**, and survive a server restart. | T |
| IF-QUE-02 | Queued commands MUST be sent when the device wakes, oldest first. | T |
| IF-QUE-03 | A user with rights to the device MUST be able to remove a command while it is Queued. It is then never sent. | T |
| IF-QUE-04 | Once sending has started, removal MUST be refused. | T |
| IF-QUE-05 | Each command MUST end as Done, Failed or Cancelled, and record who created or removed it and when. | T |
| IF-QUE-06 | A command not delivered because the device slept again MUST return to Queued. | T |
| IF-QUE-07 | Queued commands MUST be kept when a registration expires, and sent when the same device registers again. | T |

## 11. Factory reset

Default settings are read-only Lua files in the firmware, as in the `iot` repo. Changed settings are stored
separately and take priority.

| ID | Requirement | Verify |
|---|---|---|
| IF-RST-01 | The server MUST be able to start a factory reset (`/3/0/5`), and so MUST the physical button. | T |
| IF-RST-02 | A reset MUST delete all changed settings, including network details, server settings and saved sessions, then reboot and apply the Lua defaults. The one exception is the current bootstrap key and identity for the default server, which MUST be kept. | T |
| IF-RST-03 | A reset MUST NOT delete factory data: serial, device key, setup password, default server address and hardware calibration. | T |
| IF-RST-04 | The device MUST answer the reset command before it reboots. | T |
| IF-RST-05 | Our server MUST ask for confirmation before queuing a reset, warning that network details will be lost. | T |

## 12. Open items

Close these before building the parts they affect.

1. Does Eclipse Leshan support everything above, including Connection ID and LwM2M 1.1.1? Check before approval.
2. Largest report that fits one datagram on the chosen modem; block-wise is needed above it.
3. Register the cellnode Settings object with OMA: process and cost.
4. How a sensor fault is reported: Device error code (`/3/0/11`) or the Filling level quality indicator.
