# Status Quo

VolumeDriver is configured from a JSON file. A Python API call to pass a new JSON config to a running VolumeDriver exists. Keys can be divided into 3 categories:
* dynamically reconfigurable: these settings are reconfigurable at runtime, e.g. the default DTL configuration, ...
* reconfigurable across restarts: ClusterCache mountpoints, SCO Cache params, ...
* not reconfigurable: cluster ID, node ID, ...
.
The Python APIs update_configuration call returns a list of successfully applied updates.

Volumes can be created with a number of interfaces, the most limiting one at the moment being the filesystem interface: the only available input there is the path. Since the path is not stable (the parent directory could be renamed, ...), volumes are identified by UUIDs (also used for the backend namespace/bucket). To create a volume, default values (specified in the JSON config of the VolumeDriver) are used which can later on be overridden using Python API calls. Python API calls are automatically routed to the node owning the volume being targetted.

# Using etcd

## C++ libs

* https://github.com/suryanathan/etcdcpp + JSON parsing using boost::property_tree / or RapidJSON (http://rapidjson.org/ ) ?

## VolumeDriver

Individual keys or whole sections of the current config could be mapped to keys in etcd (cf. https://github.com/openvstorage/openvstorage/wiki/Shared-configuration-management ).

### Starting Up

On startup VolumeDriver is passed the relevant information to contact an etcd cluster and retrieves the relevant configuration from there.

### Updating The Configuration At Runtime

Configuration updates might need orchestration (adding a new Arakoon node for example requires adding its NodeId, IP address and TCP port (from the VolumeDriver POV), let alone starting it up in the first place before notifying consumers). Watching individual keys will lead to VolumeDriver having to deal with partial updates. Instead it's preferable to introduce a special key to watch for config updates.
Since not all keys can be reconfigured dynamically or invalid values could be rejected, it's also necessary to offer a channel (a key in etcd) for feedback that e.g. returns the list of successfully applied updates.

### Challenges / Open Questions

* updates to keys that are reconfigurable across restarts - these will be out of sync with the real state until VolumeDriver was restarted. VolumeDriver offers a Python API call to retrieve the running configuration / the running configuration could also be dumped to etcd on request.

## Volume Management

Idea: manage the lifecycle of a volume

### Challenges / Open Questions

* addressing volumes: paths are not stable identifiers due to renaming
* consistency: volume configuration information is currently stored in the backend namespace / Arakoon. Keeping that in etcd as well poses the danger of ending up with inconsistencies, e.g. a volume is successfully migrated from node N -> M but updating etcd fails
* locating volumes: volumes must be reconfigured on their owning node - how can this be efficiently married with watchers?
* which role will the Python API play, i.e. what is done via the API and what via etcd?
