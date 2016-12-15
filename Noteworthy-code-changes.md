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

# Changes as of 2016-12-09

Version runfiles have been introduced for
ASDs (/opt/asd-manager/run/alba-asd-.version
Maintenance (/opt/asd-manager/run/alba-maintenance_<backend_name>-.version
Volumedriver (/opt/OpenvStorage/run/volumedriver_<vpool_name>.version
DTL (/opt/OpenvStorage/run/dtl_<vpool_name>.version

Changing the version numbers in any of these files should result in an available update on the node hosting the file (When clicking 'Refresh' in the Updates page in the GUI)

Also updating the related package of the service, should result in the latest version being displayed in the run file
eg: updating volumedriver-no-dedup-server should result in both the volumedriver and dtl runfiles to contain the installed version of the package (volumedriver_fs --version)

# Changes as of 2016-12-08

We now store the service metadata in the config management (arakoon or etcd)
Example of service metadata:
{"SERVICE_NAME": "workers", "WORKER_QUEUE": "udTr7ovI7HLKbNXE,ovs_masters", "STARTUP_DEPENDENCY": ""}

We will use this metadata in the config management for later use in the update when certain service files need to be regenerated (but we don't use it yet)

A suggestion for a new test could be to verify that all services displayed by 'ovs monitor services' are listed in /ovs/framework/hosts/<host_id>/services
(This should be on all nodes)

Similarly for the ASD services. Services displayed by 'asd-manager monitor services' should also be in /ovs/alba/asdnodes/<node_id>/services

The content of the service metadata should at least contain the same keys in the service templates.
Eg: ovs-workers.service template contains <WORKER_QUEUE> and thus the entry in the config management should also contain this in order to regenerate this file properly

Now for the changes that might have impact for QA:

* alba-asdmanager repo

source.asdmanager.BOOTSTRAP_FILE --> source.tools.toolbox.Toolbox.BOOTSTRAP_FILE
ServiceManager.add_service has new param: delay_registration
ServiceManager.remove_service has new param: delay_unregistration

* framework-alba-plugin repo

AlbaController.get_abm_service_name now expects AlbaBackend i/o Backend
AlbaController.get_nsm_service_name now expects AlbaBackend i/o Backend + the number of the NSM service

* openvstorage repo

ArakoonInstaller.restart_cluster_remove has been removed and is now part of the shrink_cluster command
ArakoonInstaller.shrink_cluster param remaining_node_ip renamed to remaining_node_ips and is now a list i/o a string

Thats it.

PS: Externally managed clusters should definitely be tested for several reasons. 1 of those reasons is the fact that when the external cluster for eg: ovsdb arakoon is called 'foo', we now call the service in our model: arakoon-foo, while this used to be hard-coded 'arakoon-ovsdb'
