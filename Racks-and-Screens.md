![Chips with legs, copper traces and lamps on a board](https://raw.githubusercontent.com/Xserio617/create-copperlogic/main/docs/images/chips.jpg)

## Circuit Rack

It holds up to 8 finished boards that share 200,000 FE of storage and one bus. Right-click a slot with a board to insert it, with empty hands to look at it, and sneak and right-click to take it out.

## Ribbon Cable

It lies flat on floors, walls and ceilings and joins racks, boards, screens, keyboards and Interface Modules, up to 1,024 blocks. It carries 16 channels, numbered 0 to 15, with 8 bits each. **Bus Channel In** and **Bus Channel Out** read and write them. When several boards write to one channel, their values are combined with OR.

Boards can also send each other messages and whole programs over the cable: [[Talking Boards]].

## Screens

Screens grow together to a rectangle of up to 8×8 blocks. They must touch the board or rack, or be joined by Ribbon Cable.

| Part | Size | Shows |
|---|---|---|
| Text Terminal | 32×12 letters | Text, written with WR |
| Pixel Display | 64×64 pixels | Black and white picture |

With several displays on one network, right-click the screen with empty hands to change which one it shows.

## Keyboard

Right-click the Keyboard block and type. The **Keyboard Receiver** part gives the code of each key on `K` and a pulse on `STB`.

## Interface Module

Point it at a distant chest, tank, motor or Speed Controller and right-click it to choose what it does and on which channel. It can read everything a Machine Sensor reads, and also pass redstone in and out or set a speed or a Rheostat.
