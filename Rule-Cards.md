A rule card is a board made from a sentence. You click words together, and the mod builds a real circuit behind them.

> IF store fill level of any touching block falls below 20%, until 90%
> THEN give redstone on all sides while it is true

![A rule card with several rules](https://raw.githubusercontent.com/Xserio617/create-copperlogic/main/docs/images/rule_card.jpg)

## Make one

1. Open the Engineer's Table and choose **Build a rule**, or a ready template.
2. Click a word to change it. Numbers change by click or mouse wheel; hold Shift for single steps.
3. **Print** it on one Transfer Paper and make a board of it like any other design: [[Making a Board]].
4. Hang the board on the block it should watch: a chest, a tank, a machine. The block it hangs on is read first.
5. Look at it through Engineer's Goggles to read why it is on or off.

## What a rule can watch

Button on the card, item count, stored energy, store fill level, tank level, light level, redstone signal, machine speed, time, wireless signal.

Conditions can be joined. With **AND** all of them must be true, with **OR** one is enough.

## What a rule can do

Light the lamp, give redstone, set speed controller, send wireless signal. Each lasts as long as the condition is true, or for a number of seconds.

## Templates

| Template | What it does |
|---|---|
| Code lock | Opens a door only with the right two numbers. Opens as a circuit. |
| Door timer | Press the button on the card: the door stays open for five seconds. |
| Farm timer | Gives a redstone pulse every minute, for example for a harvester. |
| Remote switch | Turns a machine on with a Redstone Link from far away. |
| Speed dial | Sets a Rotation Speed Controller with a dial on the card. Opens as a circuit. |
| Stock alarm | A red lamp on the card lights up when fewer than 64 items are left. |
| Store keeper | Runs your machine while the store is getting empty and stops it when the store is full. |
| Tank keeper | Starts a pump when the tank is low and stops it at 90%. |

## Good to know

- Measured rules have two numbers, one to switch on and one to switch off. That keeps a machine from flickering around a single value.
- If two rules set the speed, the upper one wins.
- A card can hear its own redstone. Use different sides for input and output.
- **Show the circuit** opens the circuit behind the words. If you change it by hand, it is no longer linked to its rules; undo brings them back.
- Up to cost 64 a card runs on its own small battery. The window tells you when it needs power.
