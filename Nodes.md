## Nodes
_A comprehensive overview of all of the nodes the NeuroBGE Logic Editor has to offer._

**Script** and **Action** nodes attach to each other through the Script socket. NeuroBGE uses a flow system, so each connected node triggers the next node. **Input** and **Converter** nodes attach through any other node sockets, and Object node sockets attach from an Objective node to the target node. The Realtime property of most Input nodes determines whether the node will continuously update throughout runtime. **Event** nodes will trigger upon the event's occurrence. **Controller** nodes activate at their trigger and trigger the connected node. **Controller** nodes activate at their trigger and trigger the connected node. **Output** nodes determine for all connected nodes the target object for the script configuration. **Logic** nodes contain loops and variables. Moderator nodes trigger attatched nodes consecutively, with a timely relief, while Merge Script nodes connect two script nodes.
- [Action Node](#action-node)
- [Input Node](#input-node)
- [Controller Node](#controller-node)
- [Event Node](#event-node)
- [Output Node](#output-node)

#
### Action Node
Action nodes can be connected through the script nodes. The structure of the Logic Editor often contains events, actions, and outputs, connected into one cohesive script, that is run when the event is triggered.
###### Inputs
- Script
    - _Connects to a script node_
###### Outputs
- Script
    - _Connects to a script node_
```Python
Python
```

#
### Input Node
Input nodes can be connected through any nodes. They provide information to their predecessors.
###### Inputs
- Value
    - _Connects to any node_
###### Outputs
- Value
    - _Connects to any node_
```Python
Python
```

#
### Controller Node
Controller nodes can be connected through script nodes. They are activated upon being called by an action or event.
###### Inputs
- Script
    - _Connects to a script node_
###### Outputs
- Script
    - _Connects to a script node_
```Python
Python
```

#
### Event Node
Event nodes can be connected through script nodes. They call their preceding nodes upon the event's occurrence.
###### Outputs
- Script
    - _Connects to a script node_
```Python
Python
```

#
### Output Node
Output nodes can be connected through script nodes. They must be assigned an object, and provide information to action nodes on the object to manipulate.
###### Inputs
- Script
    - _Connects to a script node_
```Python
Python
```