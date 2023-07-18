# Overview

Machines in Food Dynasty are composed of a GridObject and various machine components. Components communicate with eachother using `Events` and `CheckEvents`. For example, the Food Dispenser component raises an event whenever it dispenses something. These components implement `IMachineComponent`, which also makes them visible in the `ItemExplorer`.

Additionally, all machines have `MouseEventTrigger` and `MachineEntity` components. The former listens for mouse events and raises events, allowing machines to be selected and interacted with. The later links the machine to the corresponding `MachineItemData`, allowing it to be removed and returned to the inventory.

### Examples



This is the structure of the _Bread Oven_.