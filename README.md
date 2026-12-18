# Wind turbine generator monitored by an Arduino: SolidWorks enclosure, wiring and program

**▶ Web demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/eolienne/
The 2024 and 2026 setups side by side on the same wind: oscilloscope, relays, serial monitors and power.

![Enclosure: relay and breadboard positioned in SolidWorks](images/02-relais-mise-en-position-1.png)

## The need
Personal project during **CPGE TSI** (French preparatory class, July 2024), about wind energy. The idea: a small wind turbine drives a magnet-and-coil generator, an Arduino **measures the voltage produced**, and when it is high enough it **closes a relay** that lights an LED. The LED shows that the turbine produces enough energy. The whole setup, board, relay and breadboard, fits in **an enclosure** designed in SolidWorks.

## 1. The enclosure (SolidWorks)
I started from an existing enclosure, designed for another use, whose shape I liked. **I completely remodelled it** for this setup:
- the locations of the **relay module** and of the **breadboard** (with its LED and resistor);
- the **screw holes and insert housings**, placed according to the real position of each component;
- the positioning of each component with constraints and dimensions in the assembly.

| Breadboard placed (84.73 × 63.72 mm) | Screw and insert holes |
|---|---|
| ![Breadboard placement](images/01-boitier-placement-breadboard.png) | ![Screw holes and inserts](images/06-trous-vis-inserts.png) |

**Positioning of the relay module**: dimensioned from the edges of the enclosure (5.33 / 27.84 / 25.97 mm), with its Ø 3.04 mm mounting hole aligned with an insert.

| | |
|---|---|
| ![Relay, positioning 1](images/02-relais-mise-en-position-1.png) | ![Relay, positioning 2](images/03-relais-mise-en-position-2.png) |
| ![Relay, dimensions 1](images/04-relais-cotes-1.png) | ![Relay, dimensions 2](images/05-relais-cotes-2.png) |

The relay module, the breadboard, the propeller and the mini generator are **3D models of off-the-shelf components**, used to check the space they take up. The remodelled enclosure and the assembly are my work.

## 2. Wiring and operation planned in 2024

| Block diagram | Components | Flowchart |
|---|---|---|
| ![2024 electrical diagram](images/07-schema-electrique-2024.png) | ![Components](images/08-composants-2024.png) | ![2024 flowchart](images/09-algorigramme-2024.png) |

- **Generator**: + output on **A0**, − output on **GND**.
- **1-channel relay module**: driven by **D8**.
- **Red LED + 220 Ω resistor**: connected to the relay output.
- **Capacitor**: optional.

## 3. The 2024 program: [`code/eolienne_2024`](code/eolienne_2024)
The program reads A0 every 100 ms, prints the value on the serial monitor and closes the relay when the reading exceeds **100 out of 1023** (about 0.5 V). It is simple, readable logic that matches the flowchart.

## 4. 2026 version: a program and wiring that work on a real setup
Coming back to the project, I reviewed the diagram and the code with what I know today, and I **rewrote the program** so that it works with a real generator: [`code/eolienne_2026`](code/eolienne_2026).

![2026 wiring](images/00-schema-cablage-2026.svg)

| Point | 2024 | 2026 |
|---|---|---|
| **What drives what** | The diagram sends the generator current through the relay to "activate the Arduino". | The generator is **measured** by the Arduino, and the **Arduino drives the relay**. This is already what the 2024 code does: the diagram is brought back in line with it. |
| **Protection of input A0** | Generator connected directly to A0. A magnet generator produces an **alternating** voltage: negative half-waves and peaks above 5 V are outside the input limits. | **Diode bridge**, 100 µF capacitor, **33 kΩ / 10 kΩ voltage divider** (up to about 21 V measurable) and a protective **5.1 V Zener diode**. |
| **Unit** | Raw value from 0 to 1023. | Conversion to **volts** (`× 5 / 1023 × 4.3`) and moving average over 8 readings. |
| **Threshold** | A single threshold: the relay clicks at every gust. | **Hysteresis**: closed above 3.0 V, open below 2.5 V, and **at least 2 s** between two changes. |
| **Loop** | `delay(100)` | non-blocking (`millis()`), one reading every 50 ms |
| **LED** | On the relay's NO output: **COM must also be connected to +5 V**. | Wiring clarified, and the on-board LED (D13) mirrors the relay state. |
| **Serial output** | `Tension lue: 123` (voltage read) | CSV every 500 ms (`t_ms,tension_V,moyenne_V,relais`), ready to plot |

The pin mapping and the values are detailed in [`docs/brochage.md`](docs/brochage.md).

## 5. Test: simulation of both programs
The script [`simulation/simulation.py`](simulation/simulation.py) runs both logics on the **same wind**, for 2 minutes: 5 m/s on average, with gusts, and an alternating generator. The assumptions are written at the top of the script: they are simulation values, not measurements.

![Simulation 2024 versus 2026](images/simulation-2024-2026.png)

| Result over 120 s | 2024 | 2026 |
|---|---|---|
| Relay switchings | **608** (≈ 300 per minute) | **30** (15 per minute) |
| Voltage above 5 V on A0 | **7 %** of the time | never (voltage divider and Zener) |

With an alternating voltage read every 100 ms, the reading lands randomly on a peak or a trough of the sine wave, and the relay clicks constantly. After rectification, smoothing and hysteresis, it only changes state with the real variations of the wind.

## 6. Order of magnitude: how much does a small wind turbine produce?
The recoverable power is **P = ½·ρ·S·v³·Cₚ**. Example: a 20 cm diameter propeller (S = 0.031 m²), a 5 m/s wind and an efficiency Cₚ ≈ 0.2 give **P ≈ 0.5 W**, before generator losses. That is more than enough for an LED (about 40 mW), but not to power the Arduino and the relay (over 0.5 W together: about 50 mA for the board and 70 mA for the relay coil, at 5 V). This is why the Arduino stays powered over USB, and why the turbine is **measured**, not used as a power supply. Wind speed counts cubed: at 10 m/s, you get 8 times more.

## Repository content
```
code/eolienne_2024/   2024 program, copied unchanged
code/eolienne_2026/   rewritten program: protected measurement, volts, hysteresis, millis(), CSV
simulation/           simulation.py: both programs on the same wind
docs/brochage.md      pins, exact values, 2026 setup
images/               SolidWorks screenshots of the enclosure, 2024 diagrams and flowchart, 2026 diagram, simulation
```
The SolidWorks files are not published: the repository shows the work through the screenshots.
