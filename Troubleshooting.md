## The board does nothing

Look at it through Engineer's Goggles and compare:

| State | What to do |
|---|---|
| OK | It runs. Check the sides of its redstone parts. |
| NO_POWER | It needs FE. Put a Workshop Dynamo against it or connect a cable. |
| unsoldered | Fit the Component Kit and solder it first |
| BROKEN | The design has errors. Open it at the Engineer's Table. |
| MISSING | The design is not in this world. Save it again at the table. |
| OVERLOAD | Too much work for one tick. Slow down fast clocks. |
| OSCILLATING | A loop without a clock flips without end. Put a D Flip-Flop into it. |

## Problems the editor lists

| Problem | Meaning |
|---|---|
| Short | Two outputs drive one trace. Separate them or use Tri-State Buffers. |
| Width | Wires of 1, 4 and 8 bits are joined. Use a splitter or merger. |
| Missing chip | A chip in the design is not in this world |
| Too big | More than 12 levels of chips or 24,000 parts |
| Open | An input is not connected and reads 0. Only a warning. |

## Electricity

| Problem | What to do |
|---|---|
| 0 V | One of the two wires is missing, or a Contactor or Fuse Box is open |
| Battery does not charge | It needs DC, so put a Rectifier behind the generator. If there is one, turn faster or add a magnet. |
| Wire smokes | More than 20 A. Hang a second wire next to it, or look for + touching −. |
| Bulb burnt out | More than 80 V. Take a magnet away or turn slower. Repair the bulb with a copper nugget. |
| Sparks and hissing | More than 300 V on something small. Switch off at once, then use a Transformer and a High-Voltage Line. |
| Large generator gives nothing | Its ring of housings has a gap. Goggles tell how many blocks are missing. |

## Machines

- **The Press or Mixer does nothing:** there must be exactly one block of space between it and the Basin.
- **Etching stops:** the Basin is full of Spent Acid. Pump it out.
- **A block faces the wrong way:** turn it with Create's Wrench, or hold Ctrl while placing it. See [[Placing and Turning]].
- **The Wrench does not open a window:** it only turns blocks. Use empty hands.
- **The acid recipe does not start:** the Basin needs a lit Blaze Burner below it.

Still stuck? [Open an issue](https://github.com/Xserio617/create-copperlogic/issues) with your version, your other mods and what you did.
