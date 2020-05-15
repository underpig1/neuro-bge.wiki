## Nodes
_A comprehensive overview of all of the nodes the NeuroBGE Logic Editor has to offer._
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