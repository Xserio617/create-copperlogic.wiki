Boards and Circuit Racks keep working when they move: on a train, on another contraption of Create, or on an airship of [Create: Aeronautics](https://modrinth.com/mod/create-aeronautics).

## On a train

- The train gives the boards their power.
- The part **Speed Controller Out** sets how fast the train may go: 255 is full speed, 0 stops it.
- Redstone Links reach the stations, so a train can talk to the ground.
- Screens stand still during the ride.

## Going to a place

With `go` a program of the [[Wrench Language]] knows where it should be. The other words tell it how to get there.

| Word | What it gives |
|---|---|
| `go 120, 80, -300` | Sets the place in the world: x, y, z |
| `distance` | Blocks to the place, height not counted, at most 255 |
| `left`, `right` | Degrees to turn to that side. The other one is 0. |
| `above`, `below` | Blocks to climb or to sink |
| `heading` | The way ahead: 0 south, 64 west, 128 north, 192 east |

Ahead is where you look when you read the board. Put it on the front wall of the cabin, or lay it on the floor with its upper edge to the bow.

## An autopilot

Output 0 is the drive, output 1 the rudder, output 2 the lift:

```text
go 120, 80, -300
forever
  output 0 = distance > 4
  if right > 5
    output 1 = 1
  else if left > 5
    output 1 = 2
  else
    output 1 = 0
  end
  output 2 = above > 1
  wait 2 ticks
end
```

Lead the outputs to the machines of your ship with redstone or a Rotation Speed Controller. The small gaps, 5 degrees and 1 block, keep it from swinging to and fro. For several places write one `go` after the other: when `distance` is small, set the next one.

The board only tells the way. It does not see mountains, so choose a height that is free.
