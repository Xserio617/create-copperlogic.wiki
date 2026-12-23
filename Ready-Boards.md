40 boards can be opened as a copy in the editor, under **Examples** in the parts list. The handbook runs them too. Boards that cost more than 64 need [energy](Powering-Boards).

| Board | What it does | Cost | Energy |
|---|---|---|---|
| **Lamp** | A single switch wired to an LED and a redstone output. | 4 | free |
| **Two-Key Door** | Opens only when both the left and right redstone inputs are powered. | 9 | free |
| **Switch Lock** | Unlocks only when the three switches stand at 1-0-1. | 11 | free |
| **Door Timer** | A button on the left opens the door on the right for 5 seconds. | 9 | free |
| **Blinker** | A switch enables a clock that flashes an LED and pulses redstone. | 8 | free |
| **Traffic Light** | A crossing of two roads: a counter gives right of way to one road at a time. | 52 | free |
| **Remote Toggle** | Receives a Create Redstone Link pulse and toggles a wireless output. | 21 | free |
| **Combination Lock** | Dial two numbers and press open. Wrong numbers buzz; change the constants to set your own code. | 54 | free |
| **Running Light** | Steps a lit LED across eight lamps in a continuous loop. | 50 | free |
| **Farm Timer** | Starts the harvest once a minute, or right away with the button. | 15 | free |
| **Tank Keeper** | Turns a pump on below 30% fluid and off above 90% using hysteresis. | 28 | free |
| **Stock Alarm** | Asks for a refill and sounds the alarm while the store is less than a tenth full. | 34 | free |
| **Speed Dial** | Sets a Rotation Speed Controller's RPM and direction from the board. | 17 | free |
| **Elevator Calls** | Remembers calls from three floors over Redstone Links until the lift has been there. | 69 | 3 FE/t |
| **Factory Brain** | Processor that monitors storage fill, controls machine speed and logs status. | 132 | 5 FE/t |
| **Tank Program** | A first Wrench program: turns a pump on below 20 percent and off above 90. | 113 | 4 FE/t |
| **Hello World** | Processor example that prints a greeting to a terminal and counts seconds. | 114 | 4 FE/t |
| **Reaction Game** | A small game in Wrench: press a key as soon as the screen says GO. | 122 | 4 FE/t |
| **Password Door** | A Wrench program with a list, a table and its own commands: type the right word and the door opens for 3 seconds. | 119 | 4 FE/t |
| **Typewriter** | Connects a keyboard directly to a terminal screen and hex display. | 26 | free |
| **Power OS Terminal** | Interactive MCU command shell that reads live voltage/battery/watts (PWRV/PWRL/PWRO) and switches bulbs (PACT). | 124 | 4 FE/t |
| **Bouncing Dot** | Processor program that animates a bouncing pixel on a 64x64 screen. | 108 | 4 FE/t |
| **Battery and LED** | The smallest real circuit: battery, resistor, LED. | 6 | free |
| **Capacitor Blinker** | One NOT gate, a resistor and a capacitor blink without a clock. | 4 | free |
| **NAND from Transistors** | What is inside a NAND gate: two transistors in a row. | 14 | free |
| **Two-Transistor Flasher** | The classic flasher without any chip: two LEDs take turns. | 14 | free |
| **NAND Latch** | An SR latch built from cross-coupled NAND gates that remembers one bit. | 9 | free |
| **1-Bit NAND Register** | A gated 1-bit D-latch built purely from five NAND gates. | 10 | free |
| **4-Bit Counter** | Counts from 0 to 15 with four chained flip-flops. | 35 | free |
| **Full Adder** | A 1-bit full adder made from nine NAND gates, packaged as a reusable chip. | 9 | free |
| **4-Bit Adder** | Adds two 4-bit dials by chaining four Full Adder chips together. | 50 | free |
| **1-Bit Register** | Chip: one bit of memory made of NAND gates that changes only on the rising clock edge. | 13 | free |
| **8-Bit Register** | Chip: eight 1-Bit Registers that keep one byte. | 112 | 4 FE/t |
| **ALU Slice** | Chip: adds, subtracts, ANDs or ORs one bit. | 22 | free |
| **8-Bit ALU** | Chip: eight ALU Slices that calculate with whole bytes. | 184 | 6 FE/t |
| **3-Bit Decoder** | Chip: turns a number from 0 to 7 into one active line. | 27 | free |
| **Program Counter** | Chip: counts through a program, can jump and be reset. | 88 | 3 FE/t |
| **Processor from Gates** | A working processor with registers, ALU and counter made of gates; its program counts Fibonacci numbers. | 780 | 25 FE/t |
| **Modular 8-Bit CPU** | Real CPU datapath built from Control Unit, Register File, Enhanced ALU (Z/C/N/V) and Flag Register. | 274 | 9 FE/t |
| **8-Bit Computer** | A complete 8-bit computer built from ROM, RAM, ALU and registers; prints Fibonacci. | 294 | 10 FE/t |

"Chip" boards are building blocks for other circuits: [[Custom Chips]].

Boards that print text need a Screen next to them, and those that ask for keys a Keyboard: [[Racks and Screens]].
