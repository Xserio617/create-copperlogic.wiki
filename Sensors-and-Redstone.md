## Sides of a board

Sides are named as you see them when you look at the front of the board, so a circuit works on walls, floors and ceilings.

| Side | Meaning |
|---|---|
| ANY | Reads the strongest neighbour, drives all sides |
| BACK | The block the board hangs on |
| LEFT, RIGHT | Left or right edge |
| TOP, BOTTOM | Upper or lower edge |
| FRONT | The space in front of the board |

**Redstone Input** and **Output** are on or off. The **Analog** ones carry the strength from 0 to 15.

## Machine Sensor

It reads a neighbouring block every 4 ticks and gives a number.

| Mode | Range | Reads |
|---|---|---|
| ITEMS | 0-100 | How full a store is, in percent |
| ITEM_COUNT | 0-255 | Number of items, at most 255 |
| FLUID | 0-100 | How full a tank is, in percent |
| ENERGY | 0-100 | Stored FE in percent |
| SPEED | 0-255 | Speed of a Create shaft in RPM |
| REVERSED | 0 or 1 | 1 when the shaft turns the other way |
| STRESS | 0-100 | Stress load in percent |
| COMPARATOR | 0-15 | What a comparator would read |
| LIGHT | 0-15 | Light level |
| VOLTAGE | 0-255 | Voltage of TFMG and Power Grid networks |

A **Threshold** or **Hysteresis** part turns the number into on and off.

## Setting a speed

Put the board next to a Create **Rotation Speed Controller** and use the **Speed Controller Out** part. `RPM` sets the speed from 0 to 255, `REV` changes the direction. The ready board **Speed Dial** does exactly this. On a train the same part sets the speed of the train: [[Trains and Airships]].

## Redstone Links

The wireless parts join Create's own Redstone Link network. Write the two items of the frequency into the text of the part, with a `|` between them. An empty side is an empty slot.

```text
minecraft:redstone|minecraft:lever
minecraft:copper_ingot|
```

## Far away blocks

An **Interface Module** reads or controls a distant machine over Ribbon Cable: [[Racks and Screens]].
