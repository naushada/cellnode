# 008: Mechanical and environmental

Status: **Refinement** · 2026-12-16

## 1. Scope

The case, mounting, connectors, sensor module and weather resistance of a tank level device installed
outdoors on an overhead tank, or on a concrete tank or sump.

Verification: **L** lab test, **B** bench test, **P** pilot site, **R** review.

## 2. Installation

| ID | Requirement | Verify |
|---|---|---|
| ME-INS-01 | The device MUST install on an existing tank without cutting or drilling. | P |
| ME-INS-02 | One person MUST be able to install it in 15 minutes with common hand tools. | P |
| ME-INS-03 | It MUST mount on plastic and concrete tanks, using a strap, clamp or bracket. | P, R |
| ME-INS-04 | Removing a tank lid for cleaning and refitting it MUST NOT need tools for the device or lose calibration. | P |
| ME-INS-05 | The device MUST carry its serial number and setup QR code (PRV-04), readable after outdoor ageing. A copy MUST also come in the box. | L, R |
| ME-INS-06 | The button and indicator (spec 005) MUST be usable on the mounted device without opening the case. | L, P |

## 3. Sensor module

| ID | Requirement | Verify |
|---|---|---|
| ME-SEN-01 | Ultrasonic, radar and pressure sensors MUST use one main board through one defined connector. | R, B |
| ME-SEN-02 | The connector MUST lock, be keyed against wrong insertion, and sit inside the sealed case or be sealed itself. | R, L |
| ME-SEN-03 | A sensor MUST be replaceable without replacing the main board. | B |
| ME-SEN-04 | A sensor cable MUST be UV resistant, strain relieved, and leave the case downward with a drip loop. | R, L |
| ME-SEN-05 | Any part touching drinking water MUST be certified safe for that use. | R |

## 4. Weather and strength

| ID | Requirement | Verify |
|---|---|---|
| ME-ENV-01 | The assembled case MUST meet IP65 and SHOULD meet IP67 (IEC 60529). A submersible probe MUST meet IP68. | L |
| ME-ENV-02 | The electronics MUST work from -10 to +70 °C inside the case *(provisional)*, in direct sun (IEC 60068-2-1, 2-2). | L |
| ME-ENV-03 | It MUST survive damp heat cycling without water collecting inside (IEC 60068-2-30), using a vent membrane. | L |
| ME-ENV-04 | Plastics, straps and labels MUST be UV stable for 5 years outdoors *(provisional)*. | L, R |
| ME-ENV-05 | Mounting MUST hold in 150 km/h wind *(provisional)* and have a separate safety tether. | L |
| ME-ENV-06 | No connection may open or work loose under vibration (IEC 60068-2-6). | L |
| ME-ENV-07 | External sensor, antenna and Ethernet lines MUST have surge protection (IEC 61000-4-5). Direct lightning strike is out of scope. | L |
| ME-ENV-08 | No cable or antenna may be exposed where animals can easily damage it. | R, P |
| ME-ENV-09 | The battery MUST stay within its maker's limits for charge, discharge and storage temperature on a rooftop in summer, by the choice of cell, its place in the case or a sun shield. | B, P |

## 5. Service

| ID | Requirement | Verify |
|---|---|---|
| ME-SVC-01 | The battery MUST be replaceable, and the case MUST still pass ME-ENV-01 after refitting. | L |
| ME-SVC-02 | The pilot MUST cover one full rainy season before volume production. | P |

## 6. Open items

1. Wind and temperature figures for the target regions, including cyclone coasts.
2. Which certified materials and probes are available for drinking water.
3. Test lab cost for the IP, ageing and surge tests.
4. Connector choice that serves all three sensor types.
