Only Create is required. The rest works when it is installed.

| Mod | How it connects |
|---|---|
| Create | Redstone Links, Display Links, Rotation Speed Controllers, stress and speed, Deployers, goggles |
| Mods with FE, items or fluids | Sensors read their blocks. Boards and racks take their FE, and the Power Socket joins it with wires. |
| TFMG, Power Grid | The VOLTAGE mode of the sensor reads their networks |
| Create: Aeronautics | Boards steer airships: [[Trains and Airships]] |
| CC: Tweaked | Boards and racks are peripherals |
| Create: Better Computer | Its wireless modules talk to boards over Redstone Links |

Display Links work both ways: a board's text can go to a Create Display Board, and other display sources can write on a Screen.

## CC: Tweaked

The peripheral type is `circuit_board`. `slot` is the place in a rack from 1 to 8; leave it out for the first one.

| Function | What it does |
|---|---|
| `getSlots()` | Number of slots |
| `getDesign([slot])` | Name of the design |
| `getStatus([slot])` | State of the board, see [[Troubleshooting]] |
| `getEnergy()`, `getEnergyCapacity()` | Stored FE and room for it |
| `readBus(channel)` | Value on a bus channel, 0 to 15 |
| `writeBus(channel, value)` | Write a value from 0 to 255 |
| `setInput(channel, value, [slot])` | Set an **External Data In** part |
| `getText([slot])` | Lines of the Text Terminal |
| `getPanel([slot])` | Switches, dials, lamps and their values |
| `setPanel(id, value, [slot])` | Work a switch, dial, slider or button; `id` comes from `getPanel` |

```lua
local board = peripheral.find("circuit_board")
print(board.getDesign(), board.getStatus())
board.writeBus(0, 128)
```
