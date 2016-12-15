# Changes as of 2016-12-15

https://github.com/openvstorage/framework/pull/1273

```
from ovs.lib.setup import SetupController
```
will no longer work

Now you can use:
```
from ovs.lib.nodetype import NodeTypeController 
from ovs.lib.noderemoval import NodeRemovalController 
from ovs.lib.nodeinstallation import NodeInstallationController 
```

NodeTypeController is responsible for promoting / demoting  
NodeRemovalController is responsible for removing nodes  
NodeInstallationController is responsible for installation of nodes

