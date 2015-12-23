## ETCD as shared configuration management system for Open vStorage

###  Service configuration management
An etcd cluster gets deployed on the master nodes(to be decided if auto-discovery or static configuration), all the rest become proxies in read/write modus. As such every node can locally connect to the cluster and might not require any special configuration to be passed onto the different Open vStorage services.

The Open vStorage Framework populates the majority of the configuration tree required for each services to start and every service can directly communicate with etcd to retrieve configuration.

The intention is where possible to also deduplicate to certain extent some configuration management.
If a service requires a client configuration that can be derived from an already available server entry somewhere else, then we reference it by id.
E.g.: volumedriver arakoon_cluster client config is retrieved from /ovs/arakoon/<`arakoon_cluster_id`>

As we might want to have the option to use this etcd for other purposes than only Open vStorage we would start the root of our tree under /ovs where split the config tree into different components /ovs/<`component`>

#### Framework = /ovs/framework
* /ovs/framework/cluster_id = <`cluster_id`>
* /ovs/framework/stores = {"volatile": "memcache", "persistent": "arakoon"}
* /ovs/framework/messagequeue = {"queues" : ["volumerouter",], "endpoints": ["<`ip`>:<`port`>",], "protocol": "amqp", "user": <`user`>, "password": <`encrypted_password`>}
* /ovs/framework/webapps = {"secret" : <secret>, "appname" : "api", "uiname": "api", "dbname": "api/sqlite3", "html_endpoint": "/", "dir": "webapps", "oauth2_mode": "local"}
* /ovs/framework/plugins/installed = {'generic': [], 'backends': ["alba",]}
* /ovs/framework/plugins/alba/config = {}
* /ovs/framework/audittrails = {'keep': 30}
* /ovs/framework/paths = {"basedir": "/opt/OpenvStorage", "db": "/opt/OpenvStorage/db", "celery": "/usr/bin/celery"}
* /ovs/framework/memcache = {"endpoints": [<`ip`>:<`port`>,]}
* /ovs/framework/hosts
* /ovs/framework/hosts/<`host_id`>/setupcompleted = True/False
* /ovs/framework/hosts/<`host_id`>/ssh_key
* /ovs/framework/hosts/<`host_id`>/ports = {"mds": [26300, 26399], "storagedriver": [26200,26299], "arakoon": [26400,]}
* /ovs/framework/hosts/<`host_id`>/storagedriver = {"mds_tlogs": 100, "mds_safety": 1, "mds_maxload": 75, "rsp": "/var/rsp", "vmware_mode": "ganesha"}
...

#### vPool = /ovs/vpools
* /ovs/vpools/
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/volume_router = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/filesystem = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/event_publisher = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/volume_registry = <`arakoon_cluster_id`>
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/file_driver = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/metadata_server = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/threadpool_component = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/volume_manager = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/writebuffer = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/readcache = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/backend_connection_manager = json
* /ovs/vpools/<`vpool_id`>/hosts/<`volumerouter_id`>/config/distributed_lock_store = <`arakoon_cluster_id`>

#### Arakoon = /ovs/arakoon
/ovs/arakoon/<`arakoon_cluster_id`>/config = text_ini_format or json?

#### Alba = /ovs/alba
* /ovs/alba
* /ovs/alba/asdnodes
* /ovs/alba/asdnodes/<`asd_node_id`>/config/main = {"username": <`user`>, "password": <`secret`>, "version": 1, "node_id": "ZcgHklAriUHBygyCEDDF3L0nzu5WBL2z"}
* /ovs/alba/asdnodes/<`asd_node_id`>/config/network = {"ips": [], "port": 8600}
* /ovs/alba/asds/
* /ovs/alba/asds/<`asd_id`>/config = {"home": "/mnt/alba-asd/O1bzuNBcmO3fLzrcaahAVmpVuSs9iGff/data", "asd_id": "O1bzuNBcmO3fLzrcaahAVmpVuSs9iGff", "node_id": "ZcgHklAriUHBygyCEDDF3L0nzu5WBL2z", "log_level": "info", "port": 8601}
* /ovs/alba/backends/<`backend_id`>/proxies
* /ovs/alba/backends/<`backend_id`>/proxies/<`proxy_id`>/config/main = {"log_level": "info", "manifest_cache_size": 100000, "fragment_cache_dir": <`/path/to_dir`>, "ips": ["127.0.0.1"], "port": 26203, "fragment_cache_size": 35970351104}
* /ovs/alba/backends/<`backend_id`>/proxies/<`proxy_id`>/config/abm = text_ini_format or json
* /ovs/alba/backends/<`backend_id`>/maintenance/config = json


## Volume configuration management
Next to service config management the same idea can be applied for volume config management.
The GUI/API can update the configuration of a volume in etcd and request a volumerouter to reload the configuration settings for a certain volume from etcd.
The /ovs/vpool tree can store the volume config as follows
* /ovs/vpool/<`vpool_id`>/volumes/<`volume_id`>/config = {"sco_size": 64, "dedupe_mode": <mode>, "readcache_limit": 2,"write_buffer": 1024 ,"dtl_mode": "async", "dtl_target": <`ip`>, "cache_strategy": "cacheOnWrite"}