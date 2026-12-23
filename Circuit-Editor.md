The editor opens when you choose **Draw a circuit** at the Engineer's Table. Trying things costs nothing; only printing uses Transfer Paper.

## Tools and keys

| Key | What it does |
|---|---|
| 1 | Select: move parts, click switches and dials |
| 2 or W | Wire: finds a way between two points by itself |
| 3 | Trace: draw copper by hand |
| 4 | Via: join the two copper layers |
| 5 or E | Erase |
| L | Change between the top and bottom copper layer |
| R | Turn the selected parts |
| F | Fit the board to the window |
| F1 | Open the page of the part under the mouse |
| Delete | Delete the selection |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Ctrl+A, C, X, V | Select all, copy, cut, paste |
| Ctrl+S | Save |

**Pause**, **Step** and **Reset** control the running circuit. A step moves the clocks on by half a cycle.

## Wires

A trace carries 1, 4 or 8 bits, and only pins of the same width can be joined. Use a splitter or merger to change the width. Lit traces are bright and thicker. **Net Tags** with the same label are joined without copper.

## Gates

| A | B | AND | OR | NAND | NOR | XOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

Two outputs on one trace are a short circuit. When several parts share a trace, put a **Tri-State Buffer** behind each and enable only one at a time.

## Memory and clocks

Flip-flops, registers, counters and RAM change when CLK goes from 0 to 1. A **Clock Generator** with a positive number counts game ticks for each half of its cycle. Negative numbers from -1 to -64 make that many full cycles in one tick, which processors need.

## Save and share

Designs are saved on the table under **File**. **Export** copies a design as text starting with `CC3:`, and **Import** reads it from the clipboard, so you can send it to a friend.

More: [[Parts]] · [[Volts and Amps]] · [[Custom Chips]]
