# VolumeDriver 5.7.0

ALBA: 0.7.0
buildtools: 5b6fd7a7a846da18954f21633338f18c286226d0
VolumeDriver: 814b426b74e7aaa0917336e307f455af656d37bd

## Highlights

VolumeDriver configuration in etcd, snapshot support in the C API.

# Event Changes

None.

# API Changes

* `LocalStorageRouterClient` now accepts a etcd URL (`etcd://host[:port]/path/to/config/key`) as an alternative to a path to a config file
* `LocalStorageRouterClient.update_configuration` now accepts a etcd URL (`etcd://host[:port]/path/to/config/key`) as an alternative to a path to a config file

# Config Changes

* `volumedriver_fs`
** `--config-file` command line param is deprecated in favour of `--config`
** `--config` accepts a etcd URL (`etcd://host[:port]/path/to/config/key`) as an alternative to a path to a config file

* Ganesha config
** `ovs_config_file` config key is deprecated in favour of `ovs_config`
** `ovs_config` accepts a etcd URL (`etcd://host[:port]/path/to/config/key`) as an alternative to a path to a config file

* Configuration file
** `volume_manager/failovercache_check_interval_in_seconds` is replaced with `volume_manager/dtl_check_interval_in_seconds`
** the `failovercache` section is replaced with a `distributed_transaction_log` section and the keys were renamed:
*** `failovercache_path` -> `dtl_path`
*** `failovercache_transport` -> `dtl_transport`

# Complete Config Overview

Some parameters might not be documented - these should be regarded as internal and should *not* be changed

|component | key | default value | dynamically reconfigurable | remarks |
|----------|-----|---------------|----------------------------|---------|
 | volume_router | vrouter_local_io_sleep_before_retry_usecs | "100000" | yes | delay (microseconds) before rerrying a request that failed with a retryable error | 
 | volume_router | vrouter_local_io_retries | "600" | yes | number of retry attempts for requests that failed with a retryable error | 
 | volume_router | vrouter_check_local_volume_potential_period | "1" | yes | how often to recheck the local volume potential during migration | 
 | volume_router | vrouter_volume_read_threshold | "0" | yes | number of remote read requests before auto-migrating a volume - 0 turns it off | 
 | volume_router | vrouter_volume_write_threshold | "0" | yes | number of remote write requests before auto-migrating a volume - 0 turns it off | 
 | volume_router | vrouter_file_read_threshold | "0" | yes | number of remote read requests before auto-migrating a file - 0 turns it off | 
 | volume_router | vrouter_file_write_threshold | "0" | yes | number of remote write requests before auto-migrating a file - 0 turns it off | 
 | volume_router | vrouter_redirect_timeout_ms | "0" | yes | timeout for redirected requests in milliseconds - 0 turns it off | 
 | volume_router | vrouter_backend_sync_timeout_ms | "0" | yes | timeout for remote backend syncs (during migration) - 0 turns it off | 
 | volume_router | vrouter_migrate_timeout_ms | "500" | yes | timeout for migration requests in milliseconds (in addition to remote backend sync timeout!) | 
 | volume_router | vrouter_redirect_retries | "10" | yes | number of retries to after a redirect timed out | 
 | volume_router | vrouter_id | --- | no | the vrouter_id of this node of the cluster. Must be one of the vrouter_id's s specified in the vrouter_cluster_nodes section | 
 | volume_router | vrouter_sco_multiplier | "1024" | no | number of clusters in a sco | 
 | volume_router | vrouter_routing_retries | "30" | yes | number of times the routing shall be retried in case the volume is not found (exponential backoff inbetween retries!) | 
 | volume_router | vrouter_min_workers | "4" | yes | minimum number of worker threads to handle redirected requests | 
 | volume_router | vrouter_max_workers | "16" | yes | maximum number of worker threads to handle redirected requests | 
 | volume_router | vrouter_registry_cache_capacity | "1024" | no | number of ObjectRegistrations to keep cached | 
 | volume_router_cluster | vrouter_cluster_id | --- | no | cluster_id of the volumeroutercluster this node belongs to | 
 | fuse | fuse_min_workers | "8" | yes | minimum number of FUSE worker threads | 
 | fuse | fuse_max_workers | "8" | yes | maximum number of FUSE worker threads | 
 | shm_interface | shm_region_size | "268435456" | no | size in bytes of the shared memory segment | 
 | filesystem | fs_ignore_sync | "0" | yes | ignore sync requests - AT THE POTENTIAL EXPENSE OF DATA LOSS | 
 | filesystem | fs_virtual_disk_format | --- | no | virtual disk format: vmdk or raw | 
 | filesystem | fs_raw_disk_suffix | "" | no | Suffix to use when creating clones if fs_virtual_disk_format=raw | 
 | filesystem | fs_max_open_files | "65536" | no | Maximum number of open files, is set using rlimit() on startup | 
 | filesystem | fs_file_event_rules | "[]" | no | an array of filesystem event rules, each consisting of a "path_regex" and an array of "fs_calls" | 
 | filesystem | fs_metadata_backend_type | "MDS" | no | Type of metadata backend to use for volumes created via the filesystem interface | 
 | filesystem | fs_metadata_backend_arakoon_cluster_id | "" | no | Arakoon cluster identifier for the volume metadata | 
 | filesystem | fs_metadata_backend_arakoon_cluster_nodes | "[]" | no | an array of arakoon cluster node configurations for the volume metadata, each containing node_id, host and port | 
 | filesystem | fs_metadata_backend_mds_nodes | "[]" | yes | an array of MDS node configurations for the volume metadata, each containing host and port | 
 | filesystem | fs_metadata_backend_mds_apply_relocations_to_slaves | "1" | yes | an bool indicating whether to apply relocations to slave MDS tables | 
 | filesystem | fs_metadata_backend_mds_timeout_secs | "20" | yes | timeout (in seconds) for calls to MDS servers | 
 | filesystem | fs_cache_dentries | "0" | no | whether to cache directory entries locally | 
 | filesystem | fs_dtl_config_mode | "Automatic" | no | Configuration mode : Automatic | Manual | 
 | filesystem | fs_dtl_host | "" | no | DTL host | 
 | filesystem | fs_dtl_port | "0" | no | DTL port | 
 | filesystem | fs_dtl_mode | "Asynchronous" | no | DTL mode : Asynchronous | Synchronous | 
 | filesystem | fs_enable_shm_interface | "0" | no | Whether to enable the SHM interface | 
 | event_publisher | events_amqp_uris | "[]" | yes | array of URIs, each consisting of an "amqp_uri" entry for a node of the AMQP cluster events shall be sent to | 
 | event_publisher | events_amqp_exchange | "" | yes | AMQP exchange events will be sent to | 
 | event_publisher | events_amqp_routing_key | "" | yes | AMQP routing key used for sending events | 
 | distributed_transaction_log | dtl_path | --- | no | path to the directory the DTL writes its data in | 
 | distributed_transaction_log | dtl_transport | "TCP" | no | transport to use for the DTL (RDMA|TCP) | 
 | volume_registry | vregistry_arakoon_timeout_ms | "60000" | yes | Arakoon client timeout in milliseconds for the volume registry | 
 | volume_registry | vregistry_arakoon_cluster_id | --- | no | Arakoon cluster identifier for the volume registry | 
 | volume_registry | vregistry_arakoon_cluster_nodes | --- | yes | an array of arakoon cluster node configurations for the volume registry, each containing node_id, host and port | 
 | scrub_manager | scrub_manager_interval | "300" | yes | interval (in seconds) of the ScrubManager | 
 | scrub_manager | scrub_manager_sync_wait_secs | "600" | yes | number of seconds to wait for a scrub result application to be on the backend before giving up | 
 | file_driver | fd_cache_path | --- | no | cache for filedriver objects | 
 | file_driver | fd_namespace | --- | no | backend namespace to use for filedriver objects | 
 | file_driver | fd_extent_cache_capacity | "1024" | no | number of extents the extent cache can hold | 
 | metadata_server | mds_db_type | "ROCKSDB" | no | Type of database to use for metadata. Supported values: ROCKSDB | 
 | metadata_server | mds_cached_pages | "256" | no | Capacity of the metadata page cache per volume | 
 | metadata_server | mds_poll_secs | "300" | yes | Poll interval for the backend check in seconds | 
 | metadata_server | mds_timeout_secs | "30" | no | Timeout for network transfers - (0 -> no timeout!) | 
 | metadata_server | mds_threads | "1" | no | Number of threads per node (0 -> autoconfiguration based on the number of available CPUs) | 
 | metadata_server | mds_nodes | "[]" | yes | an array of MDS node configurations each containing address, port, db_directory and scratch_directory | 
 | threadpool_component | num_threads | "4" | yes | Number of threads writting SCOs to the backend | 
 | volume_manager | metadata_path | --- | no | Directory, where to create subdirectories in for volume metadata storage | 
 | volume_manager | tlog_path | --- | no | Directory, where to create subdirectories for volume tlogs | 
 | volume_manager | open_scos_per_volume | "32" | no | Number of open SCOs per volume | 
 | volume_manager | foc_throttle_usecs | "1000" | yes | Timeout for retrying writes to the DTL | 
 | volume_manager | foc_queue_depth | "1024" | yes | Size of the queue of entries to be sent to the DTL | 
 | volume_manager | foc_write_trigger | "8" | yes | Trigger to start writing entries in the foc queue to the backend | 
 | volume_manager | clean_interval | --- | yes | Interval between runs of scocache cleanups, in seconds.
Should be small when running on ramdisk, larger when running on sata.
scocache_cleanup_trigger / clean_interval should be larger than the aggregated write speed to the scocache. | 
 | volume_manager | sap_persist_interval | "300" | yes | Interval between writing SAP data, in seconds | 
 | volume_manager | dtl_check_interval_in_seconds | "300" | yes | Interval between checks of the DTL state of volumes | 
 | volume_manager | read_cache_default_behaviour | "CacheOnRead" | yes | Default read cache behaviour, should be CacheOnWrite, CacheOnRead or NoCache | 
 | volume_manager | read_cache_default_mode | "ContentBased" | yes | Default read cache mode, should be ContentBased or LocationBased | 
 | volume_manager | required_tlog_freespace | "209715200" | yes | Required free space in the tlog directory | 
 | volume_manager | required_meta_freespace | "209715200" | yes | Required free space in the metadata directory | 
 | volume_manager | freespace_check_interval | "10" | yes | Interval between checks of required freespace parameters, in seconds | 
 | volume_manager | number_of_scos_in_tlog | "20" | no | The number of SCOs that trigger a tlog rollover | 
 | volume_manager | non_disposable_scos_factor | "1.5" | no | Factor to multiply number_of_scos_in_tlog with to determine the amount of non-disposable data permitted per volume | 
 | volume_manager | metadata_cache_capacity | "8192" | no | number of metadata pages to keep cached | 
 | volume_manager | debug_metadata_path | "/opt/qbase3/var/lib/volumedriver/evidence" | no | place to store evidence when a volume is halted. | 
 | volume_manager | arakoon_metadata_sequence_size | "10" | no | Size of Arakoon sequences used to send metadata pages to Arakoon | 
 | scocache | trigger_gap | --- | no | scocache-mountpoint freespace threshold below which scocache-cleaner is triggered | 
 | scocache | backoff_gap | --- | no | scocache-mountpoint freespace objective for scocache-cleaner | 
 | scocache | scocache_mount_points | --- | no | An array of directories and sizes to be used as scocache mount points | 
 | content_addressed_cache | read_cache_serialization_path | --- | no | Directory to store the serialization of the Read Cache | 
 | content_addressed_cache | serialize_read_cache | "1" | no | Whether to serialize the readcache on exit or not | 
 | content_addressed_cache | clustercache_mount_points | "[]" | no | An array of directories and sizes to be used as Read Cache mount points | 
 | distributed_lock_store | dls_type | "Backend" | no | Type of distributed lock store to use (default / currently only supported value: "Backend") | 
 | distributed_lock_store | dls_arakoon_timeout_ms | "60000" | yes | Arakoon client timeout in milliseconds for the distributed lock store | 
 | distributed_lock_store | dls_arakoon_cluster_id | "" | no | Arakoon cluster identifier for the distributed lock store | 
 | distributed_lock_store | dls_arakoon_cluster_nodes | "[]" | yes | an array of arakoon cluster node configurations for the distributed lock store, each containing node_id, host and port | 
 | backend_connection_manager | backend_connection_pool_capacity | "64" | yes | Capacity of the connection pool maintained by the BackendConnectionManager | 
 | backend_connection_manager | backend_type | "LOCAL" | no | Type of backend connection one of ALBA, LOCAL, or S3, the other parameters in this section are only used when their correct backendtype is set | 
 | backend_connection_manager | local_connection_path | --- | no | When backend_type is LOCAL: path to use as LOCAL backend, otherwise ignored | 
 | backend_connection_manager | s3_connection_host | "s3.amazonaws.com" | no | When backend_type is S3: the S3 host to connect to, otherwise ignored | 
 | backend_connection_manager | s3_connection_port | "80" | no | When backend_type is S3: the S3 port to connect to, otherwise ignored | 
 | backend_connection_manager | s3_connection_username | "" | no | When backend_type is S3: the S3 username, otherwise ignored | 
 | backend_connection_manager | s3_connection_password | "" | no | When backend_type is S3: the S3 password | 
 | backend_connection_manager | s3_connection_verbose_logging | "1" | no | When backend_type is S3: whether to do verbose logging | 
 | backend_connection_manager | s3_connection_use_ssl | "0" | no | When backend_type is S3: whether to use SSL to encrypt the connection | 
 | backend_connection_manager | s3_connection_ssl_verify_host | "1" | no | When backend_type is S3: whether to verify the SSL certificate's ssubject against the host | 
 | backend_connection_manager | s3_connection_ssl_cert_file | "" | no | When backend_type is S3: path to a file holding the SSL certificate | 
 | backend_connection_manager | s3_connection_flavour | "S3" | no | S3 backend flavour: S3 (default), GCS, WALRUS or SWIFT | 
 | backend_connection_manager | alba_connection_host | "127.0.0.1" | no | When backend_type is ALBA: the ALBA host to connect to, otherwise ignored | 
 | backend_connection_manager | alba_connection_port | "56789" | no | When the backend_type is ALBA: The ALBA port to connect to, otherwise ignored | 
 | backend_connection_manager | alba_connection_timeout | "5" | no | The timout for the ALBA proxy, in seconds | 
 | backend_connection_manager | alba_connection_preset | "" | no | When backend_type is ALBA: the ALBA preset to use for new namespaces | 
 | backend_garbage_collector | bgc_threads | "4" | yes | Number of threads employed by the BackendGarbageCollector | 

## Python Dict

This documentation was generated with test print_framework_parameter_dict
branch: (detached
revision: 51734a084bd5e7eded6dbbd1a228e4208c268c89
build time: Wed Jan 27 10:31:05 UTC 2016

```python

    parameters = {
        # hg branch: dev
        # hg revision: 63d8c887a77f44365f8258a78caf889cbf5fd2bc
        # buildTime: Mon Oct 12 08:55:42 UTC 2015
        'metadataserver': {
            'backend_connection_manager': {
                'optional': ['backend_connection_pool_capacity', 'backend_type', 's3_connection_host', 's3_connection_port', 's3_connection_username', 's3_connection_password', 's3_connection_verbose_logging', 's3_connection_use_ssl', 's3_connection_ssl_verify_host', 's3_connection_ssl_cert_file', 's3_connection_flavour', 'alba_connection_host', 'alba_connection_port', 'alba_connection_timeout', 'alba_connection_preset', ],
                'mandatory': ['local_connection_path', ]
            },
            'metadata_server': {
                'optional': ['mds_db_type', 'mds_cached_pages', 'mds_poll_secs', 'mds_timeout_secs', 'mds_threads', 'mds_nodes', ],
                'mandatory': []
            },
        },
        'storagedriver': {
            'backend_connection_manager': {
                'optional': ['backend_connection_pool_capacity', 'backend_type', 's3_connection_host', 's3_connection_port', 's3_connection_username', 's3_connection_password', 's3_connection_verbose_logging', 's3_connection_use_ssl', 's3_connection_ssl_verify_host', 's3_connection_ssl_cert_file', 's3_connection_flavour', 'alba_connection_host', 'alba_connection_port', 'alba_connection_timeout', 'alba_connection_preset', ],
                'mandatory': ['local_connection_path', ]
            },
            'backend_garbage_collector': {
                'optional': ['bgc_threads', ],
                'mandatory': []
            },
            'content_addressed_cache': {
                'optional': ['serialize_read_cache', 'clustercache_mount_points', ],
                'mandatory': ['read_cache_serialization_path', ]
            },
            'event_publisher': {
                'optional': ['events_amqp_uris', 'events_amqp_exchange', 'events_amqp_routing_key', ],
                'mandatory': []
            },
            'distributed_lock_store': {
                'optional': ['dls_type', 'dls_arakoon_timeout_ms', 'dls_arakoon_cluster_id', 'dls_arakoon_cluster_nodes', ],
                'mandatory': []
            },
            'distributed_transaction_log': {
                'optional': ['dtl_transport', ],
                'mandatory': ['dtl_path', ]
            },
            'file_driver': {
                'optional': ['fd_extent_cache_capacity', ],
                'mandatory': ['fd_cache_path', 'fd_namespace', ]
            },
            'filesystem': {
                'optional': ['fs_ignore_sync', 'fs_raw_disk_suffix', 'fs_max_open_files', 'fs_file_event_rules', 'fs_metadata_backend_type', 'fs_metadata_backend_arakoon_cluster_id', 'fs_metadata_backend_arakoon_cluster_nodes', 'fs_metadata_backend_mds_nodes', 'fs_metadata_backend_mds_apply_relocations_to_slaves', 'fs_metadata_backend_mds_timeout_secs', 'fs_cache_dentries', 'fs_dtl_config_mode', 'fs_dtl_host', 'fs_dtl_port', 'fs_dtl_mode', 'fs_enable_shm_interface', ],
                'mandatory': ['fs_virtual_disk_format', ]
            },
            'metadata_server': {
                'optional': ['mds_db_type', 'mds_cached_pages', 'mds_poll_secs', 'mds_timeout_secs', 'mds_threads', 'mds_nodes', ],
                'mandatory': []
            },
            'scocache': {
                'optional': [],
                'mandatory': ['trigger_gap', 'backoff_gap', 'scocache_mount_points', ]
            },
            'scrub_manager': {
                'optional': ['scrub_manager_interval', 'scrub_manager_sync_wait_secs', ],
                'mandatory': []
            },
            'shm_server': {
                'optional': [],
                'mandatory': []
            },
            'threadpool_component': {
                'optional': ['num_threads', ],
                'mandatory': []
            },
            'volume_manager': {
                'optional': ['open_scos_per_volume', 'foc_throttle_usecs', 'foc_queue_depth', 'foc_write_trigger', 'sap_persist_interval', 'dtl_check_interval_in_seconds', 'read_cache_default_behaviour', 'read_cache_default_mode', 'required_tlog_freespace', 'required_meta_freespace', 'freespace_check_interval', 'number_of_scos_in_tlog', 'non_disposable_scos_factor', 'metadata_cache_capacity', 'debug_metadata_path', 'arakoon_metadata_sequence_size', ],
                'mandatory': ['metadata_path', 'tlog_path', 'clean_interval', ]
            },
            'volume_registry': {
                'optional': ['vregistry_arakoon_timeout_ms', ],
                'mandatory': ['vregistry_arakoon_cluster_id', 'vregistry_arakoon_cluster_nodes', ]
            },
            'volume_router': {
                'optional': ['vrouter_local_io_sleep_before_retry_usecs', 'vrouter_local_io_retries', 'vrouter_check_local_volume_potential_period', 'vrouter_volume_read_threshold', 'vrouter_volume_write_threshold', 'vrouter_file_read_threshold', 'vrouter_file_write_threshold', 'vrouter_redirect_timeout_ms', 'vrouter_backend_sync_timeout_ms', 'vrouter_migrate_timeout_ms', 'vrouter_redirect_retries', 'vrouter_sco_multiplier', 'vrouter_routing_retries', 'vrouter_min_workers', 'vrouter_max_workers', 'vrouter_registry_cache_capacity', ],
                'mandatory': ['vrouter_id', ]
            },
            'volume_router_cluster': {
                'optional': [],
                'mandatory': ['vrouter_cluster_id', ]
            },
        },
    }


```