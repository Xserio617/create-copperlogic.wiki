## Install

1. Install [NeoForge](https://neoforged.net/) `21.1.x` for Minecraft `1.21.1`.
2. Put [Create](https://modrinth.com/mod/create) `6.0.9` or newer into your `mods` folder.
3. Add the `create_circuit` jar from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-copperlogic) or the [latest release](https://github.com/Xserio617/create-copperlogic/releases/latest).

On a server, the server and every player need the same version of Copperlogic.

## What you need first

Most things are made with Create machines, not at the crafting table. For a first board you want:

- a **Basin** with a **Mechanical Press** above it, and one with a **Mechanical Mixer**. Leave one block of space between the machine and the Basin.
- a **Blaze Burner** to heat the Basin for Etching Acid. Later the [Electric Heater](Electric-Machines) does it too.
- an **Engineer's Table**: press 3 copper sheets and 4 planks in a Basin
- **Transfer Paper**, a **Copper Clad Plate**, **Etching Acid**, a **Basic Component Kit** and the hand tools

[[Recipes]] lists them all. The **Engineer's Handbook** is only a book and a copper ingot.

## Your first board: a door with two keys

It opens only when the levers on both sides are on.

1. Open the Engineer's Table and choose **Draw a circuit**.
2. Place two **Redstone Inputs**, one **AND Gate** and one **Redstone Output**. Select the inputs and set their sides to left and right, and the output to top.
3. Drag from pin to pin to join them. The drawing is alive: click the inputs and watch the traces light up.
4. Click **Print** with Transfer Paper in your inventory.
5. Make the board from the print: press, etch, drill, fit, solder. See [[Making a Board]].
6. Hang the finished board on a wall between two levers, with a Redstone Lamp above it.

![Two inputs, an AND gate and an output in the circuit editor](https://raw.githubusercontent.com/Xserio617/create-copperlogic/main/docs/images/editor.jpg)

The same circuit is among the examples in the editor as **Two-Key Door**, if you want to compare.

Small boards need no energy. Larger ones do; see [Powering boards](Powering-Boards).

## Where to go next

- No interest in gates? [[Rule Cards]] make a working board from one sentence.
- Watching a chest, tank or machine: [[Sensors and Redstone]]
- 40 boards to open and take apart: [[Ready Boards]]
