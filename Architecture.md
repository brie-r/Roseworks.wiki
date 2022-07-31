# Key Terms
**Behavior**: A class that supports gameplay. Defines and holds gameplay data, then acts on that data via functions. Inherits from the Behavior interface.


**Component**: An "instance" of a behavior, stored as a single element in a behavior's data pool.


**Entity**: A collection of components that make up a single whole, like Unity's GameObjects or Unreal's Actors.


**Prefab**: A behavior that creates multiple components in a single entity, then initializes with specific default values.


### Behavior


### ECS
Stores lists of behaviors, components, and entities, with metadata for each.

Boilerplate setup + helper functions