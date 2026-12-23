The settings are in `create_circuit-server.toml`. For one world, look in its `serverconfig` folder; otherwise in `config`.

| Setting | Default | Meaning |
|---|---|---|
| `needsPower` | `true` | Large circuits need FE |
| `freeCost` | `64` | Highest cost that runs without energy |
| `costPerFe` | `32` | Cost for each 1 FE per tick |
| `budgetMicros` | `2000` | Time all circuits together may take in one tick, in µs. What does not fit runs in the next tick. |
| `gatesOnly` | `false` | Memory, arithmetic and processors must be built from gates |
| `overvoltage` | `EXPLOSION` | What too much voltage may do: `NONE`, `FIRE` or `EXPLOSION` |
| `bareWiresHurt` | `true` | Touching a bare live wire hurts |
