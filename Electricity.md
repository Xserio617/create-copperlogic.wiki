![Generators, transformer, batteries and a bulb joined by wires](https://raw.githubusercontent.com/Xserio617/create-copperlogic/main/docs/images/generators.jpg)

## A first network

1. Turn a **Workshop Generator** with a shaft at 128 RPM.
2. Put one **Electromagnet** against its side, with the pole towards the generator.
3. Hang a **Power Cord** from the generator to the tall terminals of a **Rectifier**.
4. Hang one from the low terminals of the Rectifier to a **Workshop Battery**.
5. Hang one from the battery to a **Workshop Bulb**.

Everything electric has a red + and a blue − terminal. Current leaves at + and must come back at −, so both have to be connected. If the terminals face the wrong way, turn the block with Create's Wrench: [[Placing and Turning]].

## Wires

| Wire | Stands | Reaches | Joins |
|---|---|---|---|
| Copper Wire | 300 V, 20 A | 24 blocks | One terminal with another |
| Power Cord | 300 V, 20 A | 24 blocks | + with + and − with − at once |
| High-Voltage Line | 4000 V | 64 blocks | + with + and − with − at once |

Click one block, then the other. **Wire Connectors** lead wires around corners, **High-Voltage Insulators** carry the High-Voltage Line. **Cable Scissors** take wires down; sneak to take all wires off a block.

Copper Wire and the High-Voltage Line are bare and hurt from 24 V up. Click a wire with **Dried Kelp** to wrap it. A wrapped wire can be dyed.

## Generators

All generators give alternating current (AC).

| Generator | At 128 RPM | Stress for 1 W | Needs |
|---|---|---|---|
| Workshop | 32 to 126 V | 144 SU | Up to 4 Electromagnets around it |
| Industrial | 256 V | 96 SU | Ring of 8 Generator Housings |
| Utility | 1024 V | 72 SU | Ring of 16 Generator Housings |

1 W is 1 FE per tick. The large generators make nothing while their ring has a gap, corners included. Hang their wires on the housing. At 128 RPM they take 8,192 and 32,768 SU before they give a single watt.

Voltage of the Workshop Generator without load:

| Speed | No magnet | 2 magnets | 4 magnets |
|---|---|---|---|
| 64 RPM | 16 V | 36 V | 61 V |
| 128 RPM | 32 V | 78 V | 126 V |
| 256 RPM | 64 V | 159 V | 255 V |

## AC and DC

| Current | Works with |
|---|---|
| AC only | Transformer |
| DC only | Batteries, Electric Motor |
| Both | Bulb, Resistor, Rheostat, Electromagnet, Power Socket, switches, meters, electric machines |

The **Rectifier** turns AC into DC. It gives the peak of the wave less 1.4 V, so 40 V AC become 55 V DC. You can also build one yourself from four Diodes and a Capacitor: [[Measuring]].

## Batteries

| Battery | Voltage | Stores per block | Grows to | Charges from |
|---|---|---|---|---|
| Workshop | 44 to 52 V DC | 250,000 FE | 2×2, 2 layers | about 40 V AC at the Rectifier |
| Industrial | 220 to 260 V DC | 1,000,000 FE | 3×3, 8 layers | about 190 V AC at the Rectifier |

Batteries of one kind join when they stand together. A single column does not; height needs at least a 2×2 base. Click any block of the battery with a wire. Create's Wrench turns its terminals to any of the four sides.

The **Creative Battery** never runs out. It is only in the creative inventory.

## Bulbs

| Bulb | Light from | Burns out above | Light level |
|---|---|---|---|
| Round Bulb | 12 V | 60 V | 11 |
| Workshop Bulb | 24 V | 80 V | 15 |
| Twister Bulb | 40 V | 300 V | 15 |

The Round Bulb and the Workshop Bulb are made for 48 V, so for a Workshop Battery. The Twister Bulb is made for 240 V and hangs straight on an Industrial Battery.

## Transformers

![The transformer window](https://raw.githubusercontent.com/Xserio617/create-copperlogic/main/docs/images/transformer.jpg)

Click a Transformer and scroll over a side to give it 1 to 20 turns. The voltage follows the turns: 16 to 4 makes 192 V into 48 V. Power stays the same, so the current goes up when the voltage goes down. For a Workshop Battery let about 45 V AC come out.

## Motors

The **Electric Motor** needs DC and turns twice as many RPM as it gets volts: 96 RPM on a Workshop Battery. Swap + and − and it turns the other way. Electromagnets make it stronger.

## Switching and protecting

- **Power Switch**: by hand
- **Contactor**: by hand or redstone, so a board can switch a big machine
- **Fuse Box**: cuts the power at 16 A. Sneak and click with empty hands to set the limits for current and voltage. Click it to switch it on again.

## Joining with other mods

The **Power Socket** joins wires and FE. Against a rack, a board or a machine of another mod it feeds that block. Against a Dynamo or another mod's generator it feeds the wires with 60 V DC.

## Too much voltage

Small blocks and wires stand 300 V. Above that they spark and burn, and from 900 V on they explode. Hang a Transformer first, and a Fuse Box set to 300 V behind a Utility Generator. Servers can turn this off: [[Server Settings]].

Next: [[Electric Machines]] · [[Measuring]] · [[Materials]]
