# Overview

Machines in Food Dynasty are composed of a GridObject and various machine components. Components communicate with eachother using `Events` and `CheckEvents`. For example, the Food Dispenser component raises an event whenever it dispenses something. These components implement `IMachineComponent`, which also makes them visible in the `ItemExplorer`.

Additionally, all machines have `MouseEventTrigger` and `MachineEntity` components. The former listens for mouse events and raises events, allowing machines to be selected and interacted with. The later links the machine to the corresponding `MachineItemData`, allowing it to be removed and returned to the inventory.

## Assets

Some components require separate assets for filters and modifiers. These are regular `ScriptableObject` types that are created in the editor or the `ItemExplorer`.

### Filters

`FoodFilterGroups` filter out food based on traits. They are composed of multiple `FoodFilters` which target one trait each.


![bild](https://github.com/Kesomannen/FoodDynasty/assets/113015915/ff6c167e-307a-40b2-9752-a272eb2897eb)

_Example of simple filter group that checks for cooked bread. It has two filters: one that checks for the `Dough` tag, and a second one for the `Baked` tag._

### Modifiers

`FoodModifierGroups` modify Food sell price, appearance and traits. The sell price 

## Examples

![BreadOven drawio](https://github.com/Kesomannen/FoodDynasty/assets/113015915/5356a271-631c-42c8-9707-16a0d66e6d18)

This is the structure of the _Bread Oven_.
