The **8-bit Microcontroller** has 8 registers (`r0` to `r7`), 256 bytes of RAM, room for 2,048 instructions, a call stack 16 deep and the flags Z (zero) and C (carry).

| Pin | Use |
|---|---|
| IN0, IN1 | 8-bit inputs |
| RUN | Enable |
| RST | Reset |
| OUT0, OUT1, OUT2 | 8-bit outputs |
| STB | Goes high for a moment with every write to OUT2, for screens |

## Instructions

| Instruction | What it does |
|---|---|
| `mov r, v` | Copy a register or number into r |
| `add`, `adc`, `sub` | Add, add with carry, subtract. Set Z and C. |
| `and`, `or`, `xor`, `not` | Bitwise |
| `mul`, `div`, `mod` | Unsigned, registers only |
| `inc`, `dec`, `shl`, `shr` | Add 1, take 1 away, shift by one bit |
| `cmp r, v` | Compare. Changes only Z and C. |
| `ld`, `st` | Load or store RAM at `[addr]` or `[reg]` |
| `lpm r, [r]` | Load a byte from the `.data` page |
| `in r, 0` | Read IN0 or IN1 |
| `out 0, r` | Write OUT0 to OUT2 |
| `jmp` | Always jump |
| `jz`, `jnz`, `jc`, `jnc` | Jump on Z=1, Z=0, C=1, C=0. `je`, `jne`, `jb` and `jae` are the same jumps. |
| `call`, `ret` | Call a subroutine and come back |
| `wait n` | Sleep n ticks |
| `send 3, r` | Send r as a message on channel 3 |
| `recv r, 3`, `mail r, 3` | Take the oldest message, count how many wait |
| `goal n, r` | Set one byte of the place to go to: 0, 1 are x, 2, 3 are y, 4, 5 are z, the low byte first |
| `nav r, n` | 0 distance, 1 left, 2 right, 3 above, 4 below, 5 heading, 6 to 11 the place of the board |
| `pact r` | Switch the electric blocks next to the board, or move a Rheostat to r |
| `rnd`, `nop`, `hlt` | Random byte, do nothing, halt |

Also understood: `.const NAME value`, `label: .data "TEXT", 10, 0`, `0xFF`, `0b1010`, `'A'` and comments after `;`.

```text
; count on OUT0 once a second
loop: inc r0
      out 0, r0
      wait 20
      jmp loop
```

**Turn into Assembly** changes a Wrench program for good; there is no way back.

You can also build the processor yourself: [[From Gates to a CPU]].
