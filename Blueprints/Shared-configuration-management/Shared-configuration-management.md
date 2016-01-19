## ETCD as shared configuration management system for Open vStorage

###  Service configuration management
An etcd cluster gets deployed on the master nodes(to be decided if auto-discovery or static configuration), all the rest become proxies in read/write modus. As such every node can locally connect to the cluster and might not require any special configuration to be passed onto the different Open vStorage services.

The Open vStorage Framework populates the majority of the configuration tree required for each services to start and every service can directly communicate with etcd to retrieve configuration.

The intention is where possible to also deduplicate to certain extent some configuration management.
If a service requires a client configuration that can be derived from an already available server entry somewhere else, then we reference it by id.
E.g.: volumedriver arakoon_cluster client config is retrieved from /ovs/arakoon/$arakoon_cluster_id

As we might want to have the option to use this etcd for other purposes than only Open vStorage we would start the root of our tree under /ovs where split the config tree into different components /ovs/<`component`>

### ETCD Tree
#### Framework = /ovs/framework

```json
/ovs/framework/cluster_id = $cluster_id
/ovs/framework/stores = {"volatile": "memcache", "persistent": "arakoon"}
/ovs/framework/messagequeue = {
        "queues" : ["volumerouter",], 
        "endpoints": ["$ip:$port",], 
        "protocol": "amqp", "user": $user, 
        "password": <`encrypted_password`> }
/ovs/framework/webapps = {
        "secret" : <secret>, 
        "appname" : "api", 
        "uiname": "api", "dbname": 
        "api/sqlite3", 
        "html_endpoint": "/", 
        "dir": "webapps", 
        "oauth2_mode": "local"}
/ovs/framework/plugins/installed = {'generic': [], 'backends': ["alba",]}
/ovs/framework/plugins/alba/config = {}
/ovs/framework/audittrails = {'keep': 30}
/ovs/framework/paths = {
        "basedir": "/opt/OpenvStorage", 
        "db": "/opt/OpenvStorage/db", 
        "celery": "/usr/bin/celery"}
/ovs/framework/memcache = {"endpoints": [$ip:$port,]}
/ovs/framework/hosts
/ovs/framework/hosts/$host_id/setupcompleted = True/False
/ovs/framework/hosts/$host_id/ssh_key
/ovs/framework/hosts/$host_id/ports = {
        "mds": [26300, 26399], 
        "storagedriver": [26200,26299], 
        "arakoon": [26400,]}
/ovs/framework/hosts/$host_id/storagedriver = {
        "mds_tlogs": 100, 
        "mds_safety": 1, 
        "mds_maxload": 75, 
        "rsp": "/var/rsp", 
        "vmware_mode": "ganesha"}
...
```

- messagequeue
    - password: is encrypted using ??? @ask
- webapps
    - secret: @ask what is and what used for & format
    - oauth2_mode       
        -   @ask describe and show how to connect to external provider
- hosts
    - please explain, alre all properties in here ? @ask   

#### vPool = /ovs/vpools

```json
/ovs/vpools/
/ovs/vpools/$vpool_id/hosts/$volumerouter_id/
/ovs/vpools/$vpool_id/hosts/$volumerouter_id/config = json
```
- @ask describe how link to volumerouter_id works and where is it
- @ask why param /config, or is this the json  config
- @ask I expect this is incomplete & json is other config section

#### Arakoon = /ovs/arakoon
```
/ovs/arakoon/$arakoon_cluster_id/config = text_ini_format or json?
```
- @ask I am sure there is more info here, please describe

#### Alba = /ovs/alba

```json
/ovs/alba
/ovs/alba/asdnodes
/ovs/alba/asdnodes/<`asd_node_id`>/config/main = 
        {"username": $user, 
        "password": $secret, 
        "version": 1, 
        "node_id": "ZcgHklAriUHBygyCEDDF3L0nzu5WBL2z"}
/ovs/alba/asdnodes/<`asd_node_id`>/config/network = {"ips": [], "port": 8600}
/ovs/alba/asds/
/ovs/alba/asds/$asd_id/config = {
        "home": "/mnt/alba-asd/O1bzuNBcmO3fLzrcaahAVmpVuSs9iGff/data", 
        "asd_id": "O1bzuNBcmO3fLzrcaahAVmpVuSs9iGff", 
        "node_id": "ZcgHklAriUHBygyCEDDF3L0nzu5WBL2z", 
        "log_level": "info", 
        "ips": [], 
        "port": 8601, 
        "limit": 99}
/ovs/alba/backends/$backend_id/proxies
/ovs/alba/backends/$backend_id/proxies/$proxy_id/config/main = {
        "log_level": "info", 
        "manifest_cache_size": 100000, 
        "fragment_cache_dir": <`/path/to_dir`>, 
        "ips": ["127.0.0.1"], 
        "port": 26203, 
        "fragment_cache_size": 35970351104}
/ovs/alba/backends/$backend_id/proxies/$proxy_id/config/abm = text_ini_format or json
/ovs/alba/backends/$backend_id/maintenance/config = json
```

- asdnode
    - the node_id, who generates? @ask
- asd/config
    - @ask why this long id in home
    - @ask limit? 
- backends
    - @ask   abm section???
    - @ask json is prob more config what is it (2x this remark)

- *@ask why usage of /config/main ... its the config why not right location key and then appropriate json like in other sections (as dict !!!, can be dict in dict if no choice)*
- @ask please describe the json

#### Arakoon

The same principal, but again, there's an immutable part in the configuration. Cluster evolution is in a first implementation still orchestrated by the framework.

- @ask complete, there is nothing here

#### Volumedriver

VolumeDriver is configured from a JSON file. 
A Python API call to pass a new JSON config to a running VolumeDriver exists. 
Keys can be divided into 3 categories:

* dynamically reconfigurable: these settings are reconfigurable at runtime, e.g. the default DTL configuration, ...
* reconfigurable across restarts: ClusterCache mountpoints, SCO Cache params, ...
* not reconfigurable: cluster ID, node ID, ...

The Python APIs update_configuration call returns a list of successfully applied updates.

Volumes can be created with a number of interfaces, the most limiting one at the moment being the filesystem interface: the only available input there is the path. Since the path is not stable (the parent directory could be renamed, ...), volumes are identified by UUIDs (also used for the backend namespace/bucket). To create a volume, default values (specified in the JSON config of the VolumeDriver) are used which can later on be overridden using Python API calls. Python API calls are automatically routed to the node owning the volume being targeted.

- @ask all info is missing here, please define the json's required and location in etcd & how to signal to the vol driver


## how to (re)start / update components

### voldriver

- On startup VolumeDriver is passed the relevant information to contact an etcd cluster and retrieves the relevant configuration from there.
- @ask need example

#### Updating The Configuration At Runtime

Configuration updates might need orchestration (adding a new Arakoon node for example requires adding its NodeId, IP address and TCP port (from the VolumeDriver POV), let alone starting it up in the first place before notifying consumers). Watching individual keys will lead to VolumeDriver having to deal with partial updates. Instead it's preferable to introduce a special key to watch for config updates.
Since not all keys can be reconfigured dynamically or invalid values could be rejected, it might be preferable to offer a channel (a key in etcd) for feedback that e.g. returns the list of successfully applied updates. This however will not be taken care of in the initial implementation.


### how to start alba asd:

    $> alba asd-start --config etcd://<etcd coords>/<path_to_asd>

- The value would be the the literal json needed (maybe later more fine grained)
- The _asd_ will listen for changes, and will act accordingly is mutable configuration values (`log_level`, `ips`, `port`) changed. 
- It should die if immutable configuration values were changed.
    - @todo WRONG !!!! should not die, the asd should ignore these changes untill next restart

- @ask How does an _asd_ know that an immutable configuration value changed ? It can know this if it's running and a new config was fetched by comparing the current config with the new one. But what about a restart ? 
    - NO NEED ! immutable are fetched when asd restart's no need for ASD to do this

### how to start alba proxy:

    $> alba proxy-start --config etcd://<etc/coords>/<path_to_proxy>

- the value behind that key is again the literal json needed. 
- The `albamgr_cfg_file` changes to a *URI*
- we don't have any important persistent state (the fragment cache would be lost if that config is changed, 
but that's not a problem )

### Alba maintenance

Similar changes as above, but again, maintenance drones have no persistent state.  The team configuration is maintained inside the alba manager. 

- @ask not clear ???


## remarks

### Etcd C++ libs

* https://github.com/suryanathan/etcdcpp + JSON parsing using boost::property_tree / or RapidJSON (http://rapidjson.org/ ) ?


### Challenges / Open Questions

* updates to keys that are reconfigurable across restarts will be out of sync with the real state until VolumeDriver was restarted. 
* VolumeDriver offers a Python API call to retrieve the running configuration.
    * @todo signals should be used here


### Volume Lifecycle Management

@todo move the config section above and make nice

Next to service config management etcd can be used as a declarative API for volume configuration/lifecycle management.
The creation of a volume or update can be requested by creating or updating a volume configuration in the etcd tree.
The /ovs/vpool tree can store the volume config as follows
* /ovs/vpool/$vpool_id/volumes/<`volume_id`>/config = {"volume_router": $volumerouter_id, "name": <`name`>, "filesystem_path": "/path/to/volume", "sco_size": 64, "dedupe_mode": "non_deduped", "readcache_limit": 2048, "write_buffer": 1024 ,"dtl_mode": "async", "dtl_target": $ip, "cache_strategy": "cacheOnWrite", "parent_volume_id" : <`volume_id`>, "snapshot_id": <`snapshot_id`>}

Per volumedriver instance a thread will perform a watch on /ovs/vpool/$vpool_id/volumes/ and upon modification will figure out the action to be performed **create/clone/update/delete**

##### Challenges / Open Questions

* consistency: volume configuration information is currently stored in the backend namespace / Arakoon. Keeping that in etcd as well poses the danger of ending up with inconsistencies, e.g. a volume is successfully migrated from node N -> M but updating etcd fails
@todo you only want 1 location for your config mgmt, why would update etcd fail? is no different for arakoon
* locating volumes: volumes must be reconfigured on their owning node - how can this be efficiently married with watchers?
@todo each voldriver has their watcher, its like a signal, then it knows it needs to reload
* which role will the Python API play, i.e. what is done via the API(check status) and what via etcd?
@todo 
* What about volumes being removed from etcd which are in use by the filesystem -> Ignore and let the FUSE run into error?
@todo this is a handling error, this should never be the case if so the automator made a mistake
