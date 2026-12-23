Boards up to cost **64** run for free. Above that a board needs energy: its cost divided by 32, rounded up, in FE per tick. The editor shows cost and energy at the bottom.

Three ways to feed a board or rack:

- **Workshop Dynamo.** It turns rotation into FE and pushes it out of its four sides without a shaft. Put it against the board or rack.
- **FE from another mod.** Any NeoForge energy cable or generator works.
- **Power Socket.** It joins the wires of this mod with FE. See [[Electricity]].

| Dynamo speed | Stress | Output |
|---|---|---|
| 32 RPM | 1152 SU | 8 FE/t |
| 64 RPM | 2304 SU | 16 FE/t |
| 128 RPM | 4608 SU | 32 FE/t |
| 256 RPM | 9216 SU | 64 FE/t |

When the power goes out, RAM and flip-flops are cleared and all outputs drop to 0. Programs in ROM and the circuit itself are kept.

Server owners can change the limits or turn energy off: [[Server Settings]].
