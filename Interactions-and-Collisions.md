## Interactions and Collisions

**Collisions** can be reproduced with the _Interaction_ node. This guide covers all information on registering collisions and interactions with other objects.
### Create a collision node
Interaction nodes have an input, for the object to register collisions, and a boolean output with the value of the collision. It can be used with any condition sockets.
- ##### Input: _Object (Objective node)_
- ##### Output: _Interaction (Condition)_
### Objectives
Objective nodes provide an object socket for Interaction and Parent nodes. Their output contains the selected object.
- ##### Input: _Object_
- ##### Output: _Object (Object)_
### Interaction Events
Interaction Event nodes are triggered upon any interaction or collision with any other object. Their output contains the object of the collision.
- ##### Output: _Object (Object)_
### Colliders
Colliders take the form of bounding boxes, and are automatically generated with the use of any interaction or collision nodes.