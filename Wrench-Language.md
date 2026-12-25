Wrench is a small language for the **8-bit Microcontroller** part. One command per line, and every block closes with `end`. Place the part, select it and choose **Edit Program**.

## A first program

It keeps a tank between 20 and 90 percent. A Machine Sensor goes to `IN0`, the pump to `OUT0`.

```text
# keep the tank between 20 and 90
forever
  level = input 0
  output 1 = level
  if level < 20
    output 0 = 1    # pump on
  end
  if level > 90
    output 0 = 0    # pump off
  end
  wait 1 second
end
```

It is among the examples as **Tank Program**.

## Commands

| Command | What it does |
|---|---|
| `x = 5` | Remember a value under a name |
| `output 0 = x` | Send a value to pin OUT0, OUT1 or OUT2 |
| `if ... else ... end` | Choose. `else` and `else if` are optional. |
| `forever ... end` | Repeat without end |
| `while x < 5 ... end` | Repeat as long as it is true |
| `repeat 3 times ... end` | Repeat a number of times |
| `for i = 1 to 9 ... end` | Count. `9 down to 1` and `step 2` work too. |
| `break` | Leave the loop you are in |
| `wait 2 seconds` | Pause. 20 ticks are one second. |
| `print "HI", x, line` | Write on the screen. `line` starts a new line. |
| `print letter x` | Write a letter from its code |
| `define add x, y ... end` | Make your own command |
| `return x + y` | What your command gives: `n = add(2, 3)` |
| `list a 8` | Room for 8 values, `a[0]` to `a[7]` |
| `table t = 5, 7, "HI"` | Fixed values, read as `t[0]`. Needs no memory. |
| `power on`, `power off` | Switch the electric blocks next to the board |
| `send 3, x` | Send x to the other boards on channel 3: [[Talking Boards]] |
| `go 120, 80, -300` | Set a place in the world to go to: [[Trains and Airships]] |
| `stop` | End the program |

## Values

| Value | Meaning |
|---|---|
| `input 0`, `input 1` | What arrives at IN0 or IN1 |
| `key` | The key pressed right now, or 0. Keyboard `K` goes to IN0, `STB` to IN1. |
| `receive(3)` | The oldest number that arrived on channel 3, or 0 |
| `waiting(3)` | How many numbers wait on channel 3 |
| `distance`, `left`, `right`, `above`, `below`, `heading` | The way to the place set with `go` |
| `random` | Any number from 0 to 255 |
| `volts`, `battery`, `watts` | Voltage and charge in percent next to the board. `watts` counts in steps of 4. |
| `+ - * / mod` | Calculate. `mod` is the rest of a division. |
| `< > <= >= == !=` | Compare |
| `and`, `or`, `not` | Combine conditions |

Numbers are whole and go from 0 to 255. `250 + 10` starts over and gives 4, and dividing by 0 gives 255.

## Try it

The **Try** page of the program window runs your program without a circuit. **Next line** goes one line on and shows every value. Click IN0 or IN1 to change what arrives there.

## A bigger program

It asks for a word and opens a door. It is among the examples as **Password Door**.

```text
table secret = "BRASS"
list typed 5

forever
  print line, "PASSWORD: "
  for i = 0 to 4
    typed[i] = next_key()
    print "*"
  end
  if correct()
    print line, "OPEN"
    open_door 3
  else
    print line, "WRONG"
  end
end

define next_key
  k = 0
  while k == 0
    wait 1 tick
    k = key
  end
  if k >= 'a'       # small letters count too
    k = k - 32
  end
  return k
end

define correct
  for i = 0 to 4
    if typed[i] != secret[i]
      return 0
    end
  end
  return 1
end

define open_door long
  output 0 = 1
  wait long seconds
  output 0 = 0
end
```

What a command takes belongs to it alone. Every other name is shared by the whole program.

The **Assembly** page shows what your program becomes: [[Processor and Assembly]].
