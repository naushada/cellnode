# 003: Measurement, reporting, power and network

Status: **Refinement** · 2026-12-16

## 1. Scope

How the device measures, decides to report, saves power and picks a link. Message formats and settings are in
spec 001, the case and sensor connector in spec 008.

Verification: **T** automated test, **B** bench measurement, **P** pilot site, **R** review.

## 2. Measurement

| ID | Requirement | Verify |
|---|---|---|
| MEA-01 | The device MUST measure every measure interval (default 900 s *(provisional)*) with all links off. | T, B |
| MEA-02 | Each measurement MUST use several samples, discard outliers and take the middle value. | T |
| MEA-03 | Fill level MUST be worked out from the sensor reading, tank height and mounting offset, and limited to 0 to 100 percent. | T |
| MEA-04 | Level error MUST be within 3 percent of tank height *(provisional)* outside the sensor's blind zone. | B, P |
| MEA-05 | A reading that is impossible or missing 3 times running MUST be treated as a sensor fault (IF-DAT-09). | T |
| MEA-06 | The sensor MUST be powered only while measuring. | B |
| MEA-07 | Every reading MUST carry the time it was taken, held as `std::chrono` types in the firmware. | T, R |
| MEA-08 | Tank height (object 3435, resource 1) and mounting offset are set for each tank at the server, not on the setup page. Neither is assumed. | T, R |
| MEA-09 | Until the tank height is set, the device MUST NOT send a level or percentage, MUST report that the tank is not set up, and MUST show the measured distance on the setup page. | T |
| MEA-10 | An echo closer than the sensor's blind zone MUST be reported as full, and raise the high-level alert, not as a sensor fault. A missing echo is still a fault. | T, B |

## 3. When to report

| ID | Requirement | Verify |
|---|---|---|
| RPT-01 | Scheduled reports follow the report mode and interval (IF-DAT-03). Each MUST carry a reading taken for it or within the measure interval. | T |
| RPT-02 | Crossing a high or low threshold MUST send a report (IF-DAT-04). | T |
| RPT-03 | A threshold MUST NOT report again until the level has moved back by 5 percent *(provisional)*. | T |
| RPT-04 | A new sensor fault, a recovery and a low battery MUST each be reported once. | T |
| RPT-05 | In on-change mode each measurement MUST be compared with the last reported level, and reported if it differs by the change amount or more. | T |
| RPT-06 | In periodic mode with an interval shorter than the measure interval, the device MUST measure at the report interval. | T |
| RPT-07 | Threshold, fault and low-battery reports MUST be sent in both modes. | T |

## 4. Network

| ID | Requirement | Verify |
|---|---|---|
| NET-01 | The order MUST be Ethernet, then Wi-Fi, then cellular. Links not fitted or not configured are skipped. | T |
| NET-02 | A link counts as working only if the server is reached over it. Otherwise the next one is tried. | T, B |
| NET-03 | Time limits to reach the server *(provisional)*: Ethernet 10 s, Wi-Fi 20 s, cellular 120 s. | T, B |
| NET-04 | The modem MUST be powered only when no higher link works. | T, B |
| NET-05 | A mains-powered device MUST try higher links again every 15 minutes *(provisional)* and move when one works. | T |
| NET-06 | If the mobile network refuses the SIM, the device MUST try cellular at most once in 24 hours, and at once after a button press. | T, B |

## 5. Power

| ID | Requirement | Verify |
|---|---|---|
| PWR-01 | With default settings and good signal, a battery device MUST run at least 2 years on one battery fit. | B, P |
| PWR-02 | Sleep current of the whole board MUST be 30 µA or less *(provisional)*. | B |
| PWR-03 | Sensor, modem and Ethernet supplies MUST be switched off when not in use. | B |
| PWR-04 | The device MUST report battery percent and voltage, and warn at 20 percent. | T, B |
| PWR-05 | Below a safe voltage the device MUST stop using links, keep its stored data and not restart repeatedly. | T, B |
| PWR-06 | Repeated crashes or brown-outs MUST cause longer waits between restarts. | T |
| PWR-07 | Energy used for a measurement and for a report over each link MUST be measured and recorded for every hardware version. | B |

## 6. Battery

| ID | Requirement | Verify |
|---|---|---|
| BAT-01 | The battery MUST be three LiFePO4 32700 cells (3.2 V, 6000 mAh each) in parallel *(provisional, see open items)*. | R |
| BAT-02 | Cells MUST be from a traceable maker, carry BIS registration, state their self-discharge and temperature limits, and have their capacity checked on samples of each batch. | R, B |
| BAT-03 | A booster MUST supply the modem within its voltage range during 2 A bursts, and be off when the modem is off. | B |
| BAT-04 | Battery percent MUST be worked out from energy used as well as voltage, because LiFePO4 voltage stays nearly flat. | T, B |
| BAT-05 | The pack MUST be protected against short circuit, over-discharge and reversed fitting. | R, B |
| BAT-06 | After a battery change the energy used MUST start again from zero, declared on the setup page or by a server command. | T |

**Budget** *(estimate, to be measured; drawn from the cells, including booster loss)*

| Use per day | Assumption | mAh |
|---|---|---|
| 10 reports | on-change: 30 s each at 150 mA on 3.8 V, 85% booster | 17.5 |
| 96 measurements | 2 s at 40 mA, boosted | 2.9 |
| Sleep | 30 µA | 0.7 |
| Cell self-discharge | 2% a month of 18,000 mAh | 11.8 |
| Battery protection circuit | 5 µA | 0.1 |
| **Total** | | **33.0** |

The default is on-change, so life depends on how often the level moves by the change amount:

| Reports a day, 2% a month, no reserve | Example | Battery life on 18,000 mAh |
|---|---|---|
| 4 | level hardly moves | about 26 months |
| 10 | one drain and refill, change amount 10% (default) | about 18 months |
| 20 | one drain and refill, change amount 5% | about 12 months |
| 48 | periodic every 30 minutes | about 6 months |

**PWR-01 (2 years) is met only at about 5 reports a day or fewer, and then with no reserve.** The time each report
keeps the modem on is assumed, not measured, and dominates the result. A change is noticed only at the next
measurement. Intervals of 1 and 5 minutes are for mains devices.

## 7. Open items

1. PWR-01 (2 years) is not met with the on-change default on a tank in daily use. Measure energy per report first, then change the life target, the default or the power source. Also get self-discharge against temperature from the cell maker.
2. Level accuracy buyers need (MEA-04).
3. The blind zone of each sensor type, and whether it can tell a full tank from a blocked sensor.
4. Whether three cells fit the case design in spec 008. Confirm the budget on the bench.
