All 91 parts of the editor. A number in brackets is the width of a pin in bits; all others carry 1 bit. The cost decides which [kit](Making-a-Board#which-kit) and how much [energy](Powering-Boards) a board needs.

## Logic gates

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **NOT Gate** | A | Y | 1 | Inverts a 1-bit signal (0 becomes 1, 1 becomes 0). |
| **AND Gate** | A, B | Y | 2 | Outputs 1 only when both A and B are 1. |
| **OR Gate** | A, B | Y | 2 | Outputs 1 when either A or B is 1. |
| **NAND Gate** | A, B | Y | 1 | Outputs 0 only when both A and B are 1. |
| **NOR Gate** | A, B | Y | 1 | Outputs 1 only when both A and B are 0. |
| **XOR Gate** | A, B | Y | 2 | Outputs 1 when A and B are different. |
| **XNOR Gate** | A, B | Y | 2 | Outputs 1 when A and B are equal. |
| **Tri-State Buffer** | A, EN | Y | 1 | Passes A to Y when EN is 1, otherwise disconnects for shared buses. |
| **2:1 Multiplexer** | A, B, S | Y | 3 | Selects A when S is 0, or B when S is 1. |
| **8-bit NOT** | A (8) | Y (8) | 4 | Inverts all 8 bits of an 8-bit bus. |
| **8-bit AND** | A (8), B (8) | Y (8) | 8 | Bitwise AND across two 8-bit buses. |
| **8-bit OR** | A (8), B (8) | Y (8) | 8 | Bitwise OR across two 8-bit buses. |
| **8-bit XOR** | A (8), B (8) | Y (8) | 8 | Bitwise XOR across two 8-bit buses. |
| **8-bit Tri-State** | A (8), EN | Y (8) | 4 | Connects an 8-bit bus to Y only when EN is 1. |
| **8-bit 2:1 Mux** | A (8), B (8), S | Y (8) | 10 | Selects between two 8-bit buses using select line S. |

## Wiring and pins

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **1-bit Net Tag** | N | – | 0 | Connects all 1-bit tags sharing the same label without copper. |
| **4-bit Net Tag** | N (4) | – | 0 | Connects all 4-bit tags sharing the same label without copper. |
| **8-bit Net Tag** | N (8) | – | 0 | Connects all 8-bit tags sharing the same label without copper. |
| **8-bit Splitter** | D (8) | 0, 1, 2, 3, 4, 5, 6, 7 | 0 | Splits an 8-bit bus into eight individual 1-bit wires. |
| **8-bit Merger** | 0, 1, 2, 3, 4, 5, 6, 7 | D (8) | 0 | Combines eight 1-bit wires into a single 8-bit bus. |
| **4-bit Splitter** | D (4) | 0, 1, 2, 3 | 0 | Splits a 4-bit bus into four individual 1-bit wires. |
| **4-bit Merger** | 0, 1, 2, 3 | D (4) | 0 | Combines four 1-bit wires into a single 4-bit bus. |
| **Byte to Nibbles** | D (8) | LO (4), HI (4) | 0 | Splits an 8-bit byte into low and high 4-bit nibbles. |
| **Nibbles to Byte** | LO (4), HI (4) | D (8) | 0 | Combines low and high 4-bit nibbles into an 8-bit byte. |
| **1-bit Chip Input** | – | P | 0 | Exposes a 1-bit input pin when packaged as a chip. |
| **4-bit Chip Input** | – | P (4) | 0 | Exposes a 4-bit input pin when packaged as a chip. |
| **8-bit Chip Input** | – | P (8) | 0 | Exposes an 8-bit input pin when packaged as a chip. |
| **1-bit Chip Output** | P | – | 0 | Exposes a 1-bit output pin when packaged as a chip. |
| **4-bit Chip Output** | P (4) | – | 0 | Exposes a 4-bit output pin when packaged as a chip. |
| **8-bit Chip Output** | P (8) | – | 0 | Exposes an 8-bit output pin when packaged as a chip. |

## Memory

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **SR Latch** | S, R | Q | 2 | Sets Q to 1 on S, resets Q to 0 on R. |
| **D Flip-Flop** | D, CLK | Q, /Q | 6 | Captures D on each rising edge of CLK. |
| **T Flip-Flop** | T, R | Q | 6 | Toggles Q on each rising edge of T; R resets to 0. |
| **8-bit Register** | D (8), EN, CLK, RST | Q (8) | 24 | Stores an 8-bit value on rising CLK when EN is high. |
| **8-bit Counter** | D (8), EN, CLK, LD, RST | Q (8), CO | 30 | Counts up on CLK, loads D when LD is high, resets on RST. |
| **4 KB ROM** | A (8), PG (4) | Q (8) | 32 | Read-only memory addressed by 8-bit A and 4-bit page PG. |
| **4 KB RAM** | A (8), PG (4), D (8), WE, CLK | Q (8) | 48 | Read/write memory that stores D on rising CLK when WE is high. |
| **4-bit Flag Register** | Z, C, N, V, WE, CLK, RST | F (4) | 8 | Latches Z, C, N, V ALU flags on rising CLK into a 4-bit status bus. |
| **4x8-bit Register File** | RS1 (4), RS2 (4), RD (4), D (8), WE, CLK, RST | A (8), B (8) | 40 | Four 8-bit CPU registers (R0-R3) with dual read ports A, B and write port D. |
| **16x8-bit Hardware Stack** | D (8), PUSH, POP, CLK, RST | Q (8), EMPTY, FULL | 28 | LIFO stack memory (PUSH/POP on CLK) with EMPTY and FULL flags for CALL/RET. |

## Arithmetic

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **8-bit Adder** | A (8), B (8), CI | S (8), CO | 20 | Adds A + B + carry-in CI, outputting sum S and carry-out CO. |
| **8-bit ALU** | A (8), B (8), OP (4) | Y (8), C, Z | 40 | Performs 16 arithmetic and bitwise ops selected by 4-bit OP. |
| **Enhanced 8-bit ALU** | A (8), B (8), OP (4), CI | Y (8), Z, C, N, V | 48 | 16-operation 8-bit ALU with carry-in and full Z, C, N, V status flags. |
| **8-bit Comparator** | A (8), B (8) | <, =, > | 16 | Compares unsigned bytes A and B, driving <, =, and >. |
| **4-to-16 Decoder** | A (4), EN | LO (8), HI (8) | 8 | Activates one of 16 output bits across LO and HI when EN is high. |
| **Threshold** | A (8) | >= | 8 | Outputs 1 when 8-bit input A is at or above the threshold. |
| **Hysteresis** | A (8) | Y | 10 | Turns on at Hi and stays on until A falls to Lo. |

## Timers and clocks

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **Clock Generator** | EN | CLK | 4 | Generates a repeating square wave while EN is high. |
| **Delay** | A | Y | 4 | Delays changes on input A by the configured number of ticks. |
| **Pulse Generator** | A | Y | 4 | Emits a fixed-length pulse on each rising edge of A. |

## Front panel

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **1-bit Constant** | – | Y | 0 | Outputs a constant 0 or 1. |
| **8-bit Constant** | – | Y (8) | 0 | Outputs a constant 8-bit number (0-255). |
| **Toggle Switch** | – | Y | 1 | Interactive 1-bit switch clickable in editor and on placed boards. |
| **Push Button** | – | Y | 1 | Outputs 1 for a short duration when clicked. |
| **Rotary Dial** | – | Y (8) | 2 | Interactive 8-bit dial (0-255) adjustable by clicking. |
| **Indicator LED** | A | – | 1 | Lights up in the chosen colour when input A is non-zero. |
| **Hex Display** | A (8) | – | 6 | Displays an 8-bit value as two hexadecimal digits. |
| **Value Probe** | A (8) | – | 2 | Shows the live decimal value of an 8-bit net. |
| **Buzzer** | A | – | 2 | Plays a pitched beep in the world while input A is high. |

## Volts and amps

| Part | Pins | Cost | What it does |
|---|---|---|---|
| **Battery** | +, - | 4 | Gives a steady voltage, 1 to 24 V. |
| **Ground** | 0V | 0 | The point that counts as 0 V. |
| **Resistor** | A, B | 1 | Limits the current: volts divided by ohms. |
| **Potentiometer** | A, B, W | 2 | A resistor with a slider. W is the slider. |
| **Capacitor** | A, B | 1 | Stores charge, fills and empties slowly. |
| **Diode** | A, K | 1 | Lets current through from A to K only. |
| **Light-Emitting Diode** | A, K | 1 | A real LED: brighter with more current, burns out above 50 mA. |
| **NPN Transistor** | B, C, E | 1 | A small current into B switches a large one from C to E. |
| **PNP Transistor** | B, C, E | 1 | Like NPN the other way round: conducts while B is low. |
| **Volts to Number** | A, D (8) | 8 | Turns 0 to 5 V into 0 to 255. |
| **Number to Volts** | D (8), A | 8 | Turns 0 to 255 into 0 to 5 V. |

## World

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **Redstone Input** | – | Y | 2 | Reads digital redstone power (0 or 1) from a board side. |
| **Redstone Output** | A | – | 2 | Emits full redstone power (15) to a board side when A is high. |
| **Analog Redstone In** | – | Y (4) | 3 | Reads 4-bit redstone strength (0-15) from a board side. |
| **Analog Redstone Out** | A (4) | – | 3 | Emits 4-bit redstone strength (0-15) to a board side. |
| **Wireless Link In** | – | Y, S (4) | 6 | Receives Create Redstone Link signals on a 2-item frequency. |
| **Wireless Link Out** | A | – | 6 | Transmits digital Create Redstone Link signals on a 2-item frequency. |
| **Analog Wireless Out** | A (4) | – | 6 | Transmits 4-bit Create Redstone Link strength (0-15). |
| **Machine Sensor** | – | Y (8) | 8 | Reads items, fluid, energy, speed, stress or light from a neighbour. |
| **Speed Controller Out** | RPM (8), REV | – | 8 | Sets RPM and direction on a neighbouring Create Speed Controller, or on the train it rides on. |
| **Bus Channel In** | – | Y (8) | 4 | Reads an 8-bit value from a shared rack/cable bus channel (0-15). |
| **Bus Channel Out** | A (8) | – | 4 | Writes an 8-bit value to a shared rack/cable bus channel (0-15). |
| **External Data In** | – | Y (8) | 4 | Receives 8-bit data written by external mod peripherals. |

## Board to board

They need the same Ribbon Cable or Circuit Rack: [[Talking Boards]].

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **Send Message** | A (8), SEND | – | 6 | Sends A to the other boards on the Ribbon Cable. No message gets lost. |
| **Receive Message** | – | Y (8), STB | 6 | Takes the messages of a channel one after the other. |
| **Send Program** | SEND | – | 10 | Sends the program of this board's processor to other boards. |
| **Receive Program** | – | OK | 10 | Loads a program from the cable into this board's processor. |

## Computer

| Part | In | Out | Cost | What it does |
|---|---|---|---|---|
| **8-bit Microcontroller** | IN0 (8), IN1 (8), RUN, RST | OUT0 (8), OUT1 (8), OUT2 (8), STB | 96 | Runs programs you write in Wrench or assembly. 2 inputs and 3 outputs. |
| **Text Terminal** | D (8), WR, CLR | – | 12 | 32x12 ASCII text screen written on rising WR and cleared by CLR. |
| **Pixel Display** | X (8), Y (8), ON, WR, CLR | – | 12 | 64x64 monochrome pixel display driven by X, Y, ON, WR and CLR. |
| **Keyboard Receiver** | – | K (8), STB | 8 | Outputs ASCII key codes K and strobe STB from linked Keyboards. |
| **CPU Control Unit** | OP (8), F (4), CLK, RST | ALU (4), RWE, MWE, PCLD, IMM, OUT, HLT | 36 | Decodes 8-bit opcodes and Z/C/N/V flags into ALU, register, memory, jump and halt control lines. |
