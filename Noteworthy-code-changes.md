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


