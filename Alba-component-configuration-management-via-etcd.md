## startup

### asd:

#### currently:

    $> alba asd-start --config path_to_config.json

the config file is something like this:

    {
      "node_id": "055a61c0_0",
      "home": "/home/romain/workspace/tmp/alba/asd/00",
      "log_level": "debug",
      "ips": [],
      "port": 8000,
      "asd_id": "8000_00_055a61c0",
      "limit": 99,
    }

#### proposal:

    $> alba asd-start --config etcd://<etcd coords>/<path_to_asd>

The value would be the the literal json needed (maybe later more fine grained)
The _asd_ will listen for changes, and will act accordingly is mutable configuration values (`log_level`, `ips`, `port`) changed. It should die if immutable configuration values were changed.

#### Question:
How does an _asd_ know that an immutable configuration value changed ? It can know this if it's running and a new config was fetched by comparing the current config with the new one. But what about a restart ?  

### Kinetic: 
Not possible.

### Alba proxy:

#### currently: 

    $> alba proxy-start --config <path_to_proxy_config>

The json looks something like this:

    {
      "port": 10000,
      "albamgr_cfg_file": "/home/romain/workspace/tmp/arakoon/abm.ini",
      "log_level": "debug",
      "fragment_cache_dir":
      "/home/romain/workspace/tmp/alba/proxies/00/fragment_cache",
      "manifest_cache_size": 100000,
      "fragment_cache_size": 100000000
    }

#### proposal
   
    $> alba proxy-start --config etcd://<etc/coords>/<path_to_proxy>

the value behind that key is again the literal json needed. The `albamgr_cfg_file` changes to a *URI*
Here, we don't have any important persistent state (the fragment cache would be lost if that config is changed, 
but that's not a real problem )

### maintenance
Similar changes as above, but again, maintenance drones have no persistent state.  The team configuration is maintained inside the alba manager. 

### Arakoons

The same principal, but again, there's an immutable part in the configuration. 
#### Question: how to support cluster evolution (grow, shrink) ? 