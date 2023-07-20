# Overview

Food in Food Dynasty is represented by the `FoodBehaviour` component. It contains a sell price and a reference to a `ModelProvider`. `ModelProvider` is an abstract class, which handles incoming `FoodModelModifiers` and restoring the food's model when it is disposed. `FoodBehaviour` also maintains a dictionary of traits, which are mainly used by Machines for applying effects and boosts.

## Traits

The trait system is instrumental to Food Dynasty. At its core, a trait is simply a key coupled with a value. There are also tag traits, which don't have any value. Keys are hashed for improved performance. While you could add a trait with any key of any type, the `FoodTraitDatabase` exists to constrain the usage to a user-defined set of keys and types, and to provide a smooth editor experience. The `FoodTraitSelection` struct creates a text input field in the inspector and retrieves the corresponding hash and type from the database, which are then accessible from code. The trait database and its connected features can handle traits of int, float and boolean types as well as tags.