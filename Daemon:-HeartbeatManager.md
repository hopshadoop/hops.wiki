The `HeartbeatManager` checks for Datanodes that have not sent a heartbeat in the established interval and removes said nodes and their associated blocks from the filesystem.

Note: On the Datanode, the `BPServiceActor.offerService` periodically sends heartbeats to the Namenode.
The response to these heartbeats contains a list of commands from the Namenode that will be executed on the Datanode.
