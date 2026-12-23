The **Volts** tab of the editor holds real components. They have no inputs and outputs; current flows wherever the voltage pushes it. They share the copper with the gates.

| Part | What it does |
|---|---|
| Battery | A steady voltage, 1 to 24 V |
| Ground | Counts as 0 V. All grounds are joined. |
| Resistor | Limits the current |
| Potentiometer | Divides a voltage with a slider |
| Capacitor | Fills and empties slowly |
| Diode | One-way street from A to K |
| Light-Emitting Diode | Shines with current, burns out above 50 mA |
| NPN Transistor | Conducts while B is high |
| PNP Transistor | Conducts while B is low |

## The first LED

Join a battery, a resistor and an LED in a ring. The LED keeps about 1.9 V for itself and the resistor gets the rest:

```text
I = (5 V - 1.9 V) / 330 ohm = 9 mA
```

Point at a part to read its volts and milliamperes. If the LED burns out, use a larger resistor and restart the circuit.

## Together with gates

A gate gives 5 V for 1 and 0 V for 0. An input reads 1 from 3 V up and 0 from 2 V down. In between it keeps what it had. **Volts to Number** and **Number to Volts** translate between 0 to 5 V and 0 to 255.

## Time

Ohms times farads gives the time in seconds: 10 kΩ with 100 µF makes one second. The ready board **Capacitor Blinker** blinks this way without a clock.

## Limits

One step is a game tick, a twentieth of a second, so nothing here is faster than that. Up to 48 joined points are worked out together.

These parts live on a board. For wires, generators and motors in the world see [[Electricity]].
