HopsFS uses a distributed in-memory database for storing filesystem metadata. Following is a grouped list of metadata tables maintained by the system.

##Blocks

* hdfs_block_infos
* hdfs_block_lookup_table
* hdfs_safe_blocks
* hdfs_invalidated_blocks
* hdfs_pending_blocks
* hdfs_block_checksum
* hdfs_replicas
* hdfs_corrupt_replicas
* hdfs_excess_replicas
* hdfs_replica_under_constructions
* hdfs_under_replicated_blocks

##Inodes

* hdfs_inodes
* hdfs_inode_attributes
* hdfs_inode_dataset_lookup

##Erasure coding

* hdfs_encoding_status
* hdfs_encoding_jobs

##Users and groups

* hdfs_users
* hdfs_groups
* hdfs_user_groups

##Logging

* hdfs_access_log
* hdfs_size_log
* hdfs_metadata_log

##Locking

* hdfs_leases
* hdfs_lease_paths

##Dontknow

* hdfs_le_descriptors
* hdfs_misreplicated_range_queue
* hdfs_path_memcached
* hdfs_storage_id_map
* hdfs_variables
* hdfs_quota_update
* hdfs_on_going_sub_tree_ops
* hdfs_repair_jobs
