# Overview

Machines in Food Dynasty are composed of a `GridObject` and various machine components. Components communicate with eachother using `Events` and `CheckEvents`. For example, the Food Dispenser component raises an event whenever it dispenses food. These components implement `IMachineComponent`, which also makes them visible in the `ItemExplorer`.

Additionally, all machines have the `MouseEventTrigger` and `MachineEntity` components. The former listens for mouse events and raises events, allowing machines to be selected and interacted with. The later links the machine to the corresponding `MachineItemData`, allowing it to be removed and returned to the inventory.

## Assets

Some components accept and/or require separate assets. These are regular `ScriptableObject` types that are created in the editor.

### Filters

`FoodFilterGroups` filter out `FoodBehaviours` based on traits. They are composed of multiple `FoodFilters` which target one trait each. For float and integer traits, filters check if the trait is in a specified range, while boolean traits are checked with a simple comparison. If a trait is not present, its default value is used (`0` for numbers, `false` for booleans). Filters checking for a tag ignore this rule and simply check if the tag exists.

![bild](https://github.com/Kesomannen/FoodDynasty/assets/113015915/ff6c167e-307a-40b2-9752-a272eb2897eb)

_Example of simple filter group that checks for cooked bread. It has two filters: one that checks for the `Dough` tag, and a second one for the `Baked` tag._

![bild](https://github.com/Kesomannen/FoodDynasty/assets/113015915/c2c6b24a-d1e0-4ac2-b2b8-6289dec4e56a)

_Example of a filter group that checks if food can be softened. It has the same filters as the previous one as well as one that checks if the `Softened` trait is between 0 and 9._

### Modifiers

`FoodModifierGroups` consist of multiple trait and model modifiers, and a sell price modifier. The sell price modifier is of the type `Modifier`, which allows for percentual, multiplicative and additive operations.

A model can be added as a base model, overriding the original one (for example baking bread), or as a topping, which adds to the original (for example adding cheese). For performance reasons, you have to provide a `GenericObjectPool` instead of a traditional prefab for model modifiers.

Trait modifiers target one trait each. Modifiers targeting int and float traits can either set or apply a `Modifier` to the current value of that trait. Bool modifiers can only set the current value, while tag modifiers simply add the tag if not already present on the `FoodBehaviour`.

![bild](https://github.com/Kesomannen/FoodDynasty/assets/113015915/409e7e1d-62fb-42a5-903b-67d230fff79e)

_Example of modifier group that bakes bread. It multiplies the sell price by 10 and applies a base model from the `Bread Pool`. It also contains one trait modifier, which adds the tag `Baked`._

![bild](https://github.com/Kesomannen/FoodDynasty/assets/113015915/bd025af5-71ea-42d6-8846-54f722a8df00)

_Example of modifier group that softens food. It will increase the food's value by 10% and the `Softened` trait by 1._

# Examples

![BreadOven drawio](https://github.com/Kesomannen/FoodDynasty/assets/113015915/5356a271-631c-42c8-9707-16a0d66e6d18)

Structure of _Bread Oven_.
