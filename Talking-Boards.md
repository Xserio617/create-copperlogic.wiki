Boards on the same Ribbon Cable, or in one Circuit Rack, can send each other messages and programs. Both boards must be running.

## Bus channel or message?

| | Bus channel | Message |
|---|---|---|
| Like | A board on the wall | A letter |
| The other board sees | The last number | Every number, one after the other |
| Good for | A level, a speed, a state | Keys, orders, counted items |

There are 16 channels of each kind, 0 to 15. They do not disturb each other.

## Messages with parts

- **Send Message** sends the number at `A` once when `SEND` turns on.
- **Receive Message** puts the next number on `Y` and beats once on `STB`. Connect `STB` to the clock of a register or to `WR` of a screen.

Sender and receiver need the same channel. Every receiving board has room for 64 messages on each channel; what does not fit is dropped. A board does not get its own messages.

## Messages in a program

```text
send 3, x              # send x on channel 3
if waiting(3) > 0      # is there something?
  x = receive(3)       # take the oldest one
end
```

If a program and a Receive Message part on the same board use the same channel, each message goes to only one of the two.

## Sending a whole program

**Send Program** sends the program of its board's processor when `SEND` turns on. Every board with **Receive Program** on the same channel loads it and starts running it.

So ten machines can have ten equal boards: improve the program on one, press its button, and all of them have it. Only the program is replaced, not the wiring. It stays after a power cut; printing or replacing the board brings the old one back.

Next: [[Racks and Screens]] · [[Wrench Language]]
