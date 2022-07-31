# Key Terms
**Behavior**: A class that supports gameplay. Defines and holds gameplay data, then acts on that data via functions. Inherits from the Behavior interface.

**Component**: An "instance" of a behavior, stored as a single element in a behavior's data pool.

**Entity**: A collection of components that make up a single whole, like Unity's GameObjects or Unreal's Actors.

**Prefab**: A behavior that creates multiple components in a single entity, then initializes with specific default values.

# Classes
## Behavior
An interface inherited by all behaviors. Includes a list of dependencies for the behavior, and Init and Tick functions, among other things.

## ECS
A static class that contains critical metadata and functions.

For behaviors
+ Instantiates behaviors and their dependencies.
+ Stores references to behaviors.
+ Stores type metadata.

For components
+ Initializes components by calling Behavior.Init().
+ Stores type metadata, component ID metadata, data ID metadata.

For entities
+ Initializes entities with or without components.
+ Stores entity contents: a list of component ids.
+ Helper functions allow easy access to components in a specific entity.