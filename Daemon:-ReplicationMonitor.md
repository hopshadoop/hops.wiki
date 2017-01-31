Replication monitor ensures that all blocks (and therefore also all files) meet their replication requirements.
To do so, it periodically performs a number of operations.
For each block, it verifies the number of replicas available and if that number is lower than the requested number of replicas, then it does the following:

1. For each block, choose a “source” datanode to replicate from
2. If replication are already pending, abort.
3. Compute the number of new replicas needed
4. Select new target DataNodes for placing replicas
5. Mark the blocks for replication (pending)
6. Hand over the work to the datanodes
