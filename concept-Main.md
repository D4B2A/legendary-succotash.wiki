# Concept of Minecraft Machine Planner

```mermaid
flowchart LR
  redInput[Logic Input]
  machineInput[Machine Input]
  planner[Planner]
  nbt[output.nbt]
  redInput --> planner
  machineInput --> planner
  planner --> nbt
```