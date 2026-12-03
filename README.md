# Electricity Theft Detector (Two-Point Current Monitoring)

A low-cost monitoring design that detects electricity theft **after the meter** in apartments, and keeps a dated log as proof for the resident.

> Student project done as part of SRP at **[College name]**, **[Year]**, guided by **[Guide name]**.

---

## 1. Problem

In an apartment, the meter is downstairs and the flat is upstairs. The wire between them runs through the building. Someone can tap that wire halfway and run a heater or AC from it. The meter counts that power, so the resident **pays a higher bill and cannot prove why**.

## 2. Idea

Think of a water pipe: if 100 litres leave the tank but only 70 reach your tap, 30 litres are leaking in the middle.

Measure current at two points **at the same moment**:

- **Point A:** on the wire just after the meter (what is sent)
- **Point B:** at the flat's main board (what actually arrives)

If A is clearly bigger than B for several readings in a row, power is leaving the wire in between.

## 3. Block diagram

```mermaid
flowchart LR
    M[Electricity meter] --> A[Clamp sensor A<br/>meter side]
    A --> W[Wire through building<br/>thief may tap here]
    W --> B[Clamp sensor B<br/>flat main board]
    B --> H[Home loads]
    T[Thief load] -. taps wire .-> W
    A --> EA[ESP32 node A]
    B --> EB[ESP32 node B]
    EA -- ESP-NOW / Wi-Fi --> EB
    EB --> D{Compare A and B<br/>gap above threshold<br/>3 readings in a row?}
    D -- yes --> AL[Buzzer / LED<br/>phone alert]
    D -- yes --> LG[Bill Proof log<br/>date, time, A, B]
    D -- no --> OK[Normal]
```

## 4. How it works

1. A clamp current sensor (design choice: SCT-013) goes around the wire at A and at B. The wire is not cut.
2. A burden resistor turns the sensor signal into a voltage; the ESP32 reads it many times per second and calculates the RMS current.
3. Both readings are time-stamped and compared.
4. **Rule:** `gap = A - B`. If `gap > threshold` for **3 readings in a row**, raise an alert.
5. Each mismatch is saved with date and time. This is the **Bill Proof log**, which the resident can show to the electricity office.

If node B stops receiving data from node A, the system reports **"no data from A"**. It does not claim theft.

## 5. Design values

| Item | Value | Note |
|---|---|---|
| Threshold | 0.3 A | Chosen above sensor noise |
| Readings needed in a row | 3 | Avoids false alarms from noise or switching spikes |
| Reading interval | 0.5 s | So the alert comes after about 1.5 s |
| Assumed sensor noise | ±0.1 A | Modelled in simulation, to be confirmed on hardware |
| Mains voltage | 230 V | 0.3 A is about 69 W |

## 6. Simulation results

The detection rule was run in software with random sensor noise (±0.1 A). Each theft case was repeated **100 times** (40 readings each). Normal use was run for **100,000 readings**.

| Scenario | Home load | Stolen load | Detected | Average time to alert |
|---|---|---|---|---|
| Normal use | 4 A | 0 A | 0 / 100 (no false alarm) | n/a |
| Heater stolen (1000 W) | 4 A | 4.3 A | 100 / 100 | 3 readings (1.5 s) |
| AC stolen | 2 A | 6.5 A | 100 / 100 | 3 readings (1.5 s) |
| Away from home, thief active | 0 A | 4.3 A | 100 / 100 | 3 readings (1.5 s) |
| Fan stolen (60 W) | 3 A | 0.26 A | 56 / 100 within 20 s | about 9.6 s |
| LED bulb stolen (9 W) | 3 A | 0.04 A | 0 / 100 | not detectable |

**False alarms in normal use:** 0 out of 100,000 readings.

> These are **simulation** results, not hardware results. They show the rule works under the assumed noise. They do not prove how real sensors will behave. A live simulator page is included in `simulator/`.

## 7. Limitations (stated honestly)

- **Cannot detect very small thefts.** Below about 0.2 A (roughly 46 W at 230 V), sensor noise is as big as the stolen current. A single LED bulb is not detectable, and a 60 W fan is borderline.
- **Detects, does not prevent.** It raises an alert and keeps proof; it does not stop the theft.
- **Needs permission and communication.** Node A sits near the meter room, so access is needed, and A and B must reach each other (ESP-NOW, Wi-Fi or similar).
- **Can be defeated** if someone damages or disconnects a node. A real version should send "device offline" alerts.
- **Not an official meter.** It is a second opinion for the resident, not a billing device.

## 8. Power use of the device (estimate)

An ESP32 with Wi-Fi uses roughly 0.5 to 1 W. With the power adapter's losses, about 1 to 2 W per node, so two nodes running all day use about 1.5 to 3 units (kWh) a month. This is an **estimate** to be measured later.

## 9. Status

- [x] Problem statement and design
- [x] Detection rule defined and simulated
- [x] Web simulator
- [ ] Measured noise and power use on real sensors

## 10. Safety note

Real mains wiring is dangerous. Any hardware demo should use a low-voltage DC supply, or be done with a qualified electrician. Never modify or open the electricity meter.

## 11. Future work

- Smarter detection than a fixed threshold (adapt to the home's usual pattern)
- Phone alerts with saved log sync when Wi-Fi returns
- Device-offline and tamper alerts


## 12. Author

**[POLA HARSHA VARDHAN]**, ECE student, [JNTUA COLLEGE OF ENGINEERING ]. Contact: [polaharshait@gmail.com]
