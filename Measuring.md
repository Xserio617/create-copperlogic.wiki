## Multimeter

Touch one terminal, then another.

| You touch | It shows |
|---|---|
| Two different terminals | The voltage between them. A minus means you touched the lower one first. |
| Both ends of one wire | The current in the wire and the volts lost in it |
| Both terminals of one block | Volts, amps and watts |

Sneak and right-click to turn the dial to volts, amps or ohms only. Resistance can be measured only without voltage, so open the switch first.

## Voltmeter and Ampermeter

Two gauges that stay where you put them, from 0 to 4000 V and 0 to 40 A.

- The **Voltmeter** goes across: one wire to +, one to −.
- The **Ampermeter** goes into the line: cut one wire and put it in between.

Goggles show the exact number, a comparator reads the needle from 0 to 15, and a Display Link writes the value on a board.

## Resistor

Amps are volts divided by ohms: 48 V on 470 Ω give 0.1 A. The Resistor stands 500 W, then it burns. Click it to choose its rings.

| Color | Digit | Third ring |
|---|---|---|
| Black | 0 | ×1 |
| Brown | 1 | ×10 |
| Red | 2 | ×100 |
| Orange | 3 | ×1k |
| Yellow | 4 | ×10k |
| Green | 5 | ×100k |
| Blue | 6 |  |
| Violet | 7 |  |
| Grey | 8 |  |
| White | 9 |  |
| Gold |  | ×0.1 |

Yellow, violet, brown is 4, 7, ×10: 470 Ω.

## Rheostat

A Resistor with a slider. Click it to move the slider and to choose its largest value: 100 Ω, 1 kΩ or 10 kΩ. At 0 it holds back the most, at 255 almost nothing. Like the Resistor it stands 500 W.

A computer can move the slider too:

- Point an **Interface Module** at it, choose **Rheostat Out** and a channel, and send 0 to 255 with a Bus Channel Out part.
- A processor right beside it can do it without a module, with the assembly command `pact`.

## Diode

It lets current through one way only: towards its ring. The arrow on its foot shows it. It keeps 0.7 V for itself and burns above about 25 A.

Of AC it lets through one half. Four of them in a ring, a bridge, make DC out of all of it: 48 V AC become 46 V DC.

## Zener Diode

It is put in the wrong way round on purpose: the ring towards plus. It blocks up to its voltage and lets everything above it through, so the voltage across it stays the same. Click it to choose 3 to 240 V.

Always put a Resistor before it, or it burns.

## Capacitor

It charges to the voltage it hangs on and gives it back when that goes away. Hang it beside a load to bridge short gaps. Behind a bridge of diodes it holds the peak of the wave: 48 V AC become 66 V DC, like with a Rectifier. Click it to choose 1 to 100 mF. It stands 450 V.
