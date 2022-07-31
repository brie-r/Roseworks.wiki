# Key Terms
**Behavior**: A class that supports gameplay. Defines and holds gameplay data, then acts on that data via functions. Inherits from the Behavior interface.

**Component**: An "instance" of a behavior, stored as a single element in a behavior's data pool.

**Entity**: A collection of components that make up a single whole, like Unity's GameObjects or Unreal's Actors.

**Prefab**: A behavior that creates multiple components in a single entity, then initializes with specific default values.

# Classes
## Behavior


## ECS
A static class that contains critical metadata and functions.

For behaviors
+ Instantiates behaviors and their dependencies. Stores references to behaviors. Stores type metadata.

For components: Stores type and id metadata. calls Behavior.Init() to initialize components,

Contains functions for behaviors, components, and entities. These functions range from setup to 