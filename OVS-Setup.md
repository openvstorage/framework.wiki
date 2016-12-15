# Installation

For installation we make use of /opt/OpenvStorage/ovs/lib/nodeinstallation.py  
This module allows us to setup a cluster or add nodes to a cluster  
3 Commands are available to install a node
* ovs setup
* ovs setup master
* ovs setup extra

Above commands will all do the following
```
from ovs.lib.nodeinstallation import NodeInstallationController
NodeInstallationController.setup_node()
```

# Customization

For customization we make use of /opt/OpenvStorage/ovs/lib/nodetype.py  
This module allows us to create 'master' nodes or 'extra' nodes  
2 Commands are available to customize a node
* ovs setup promote
* ovs setup demote

Above commands will do the following
```
from ovs.lib.nodetype import NodeTypeController
NodeTypeController.promote_or_demote_node(<action>)
```

# Removal

For removal we make use of /opt/OpenvStorage/ovs/lib/noderemoval.py  
This module allows us to remove nodes from a cluster  
1 Command is available to remove a node
* ovs remove node <ip>

Above command will do the following
```
from ovs.lib.noderemoval import NodeRemovalController
NodeRemovalController.remove_node(<ip>)
```
