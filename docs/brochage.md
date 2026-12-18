# Pin mapping and exact behaviour

## 2024 setup (`code/eolienne_2024`)

| Item | Connection | Role |
|---|---|---|
| Generator, + output | **A0, directly** | voltage read by the ADC (0 to 1023 for 0 to 5 V) |
| Generator, − output | GND | — |
| 1-channel relay module (KY-019), control | D8 | HIGH = relay closed |
| Relay module, power | 5 V / GND | — |
| Red LED + 220 Ω resistor | between the relay's **NO** output and GND | lights up when the relay is closed, **provided COM is connected to +5 V** (not specified in 2024) |
| Capacitor | "optional" in the 2024 list | — |

Exact behaviour:

| Item | Value |
|---|---|
| Threshold | `analogRead(A0) > 100`, i.e. about **0.49 V** |
| Hysteresis | none |
| Period | `delay(100)`: one reading every ~100 ms |
| Serial message | `Tension lue: 123` (voltage read, raw value 0-1023), at 9600 baud |
| Negative voltage (alternating generator) | read as 0 by the ADC, but **outside the input limits** (−0.5 V maximum) |
| Voltage > 5 V | read as 1023, **outside the input limits** |

## 2026 setup (`code/eolienne_2026`)

```
generator ~ ──► diode bridge ──► C 100 µF ──► 33 kΩ ──► A0 ──► 10 kΩ ──► GND
                                                     └─► Zener 5.1 V ──► GND (protection)
D8 ──► relay module control            relay COM ──► +5 V
relay NO ──► 220 Ω ──► LED ──► GND       D13 (on-board LED) = copy of the relay state
```

| Item | Value |
|---|---|
| Voltage divider ratio | (33 k + 10 k) / 10 k = **4.3**, i.e. up to about 21 V measurable |
| Conversion | `V = analogRead(A0) × 5 / 1023 × 4.3` (V, after rectification) |
| Software smoothing | moving average over **8 readings**, one reading every **50 ms** |
| Hysteresis | relay **closed above 3.0 V**, **open below 2.5 V** |
| Anti-chatter | at least **2 s** between two state changes |
| Loop | non-blocking (`millis()`) |
| Serial output | every 500 ms: `t_ms,tension_V,moyenne_V,relais` (time, voltage, average, relay; CSV, header at power-up) |

## Simulation (`simulation/simulation.py`, assumptions)
- **Wind**: 5 m/s on average, with gusts (fixed seed, reproducible result).
- **Generator**: alternating, 0.9 V peak per m/s and 4 Hz per m/s.
- **Diodes**: 1.4 V drop across the bridge.
- **Capacitor**: discharges with a 0.2 s time constant.
- **Result over 120 s**: 608 switchings in 2024, against 30 in 2026. In 2024, more than 5 V on A0 for 7 % of the time.
