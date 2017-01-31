## Client
When the client has completed writing, it calls close on its `DFSOutputStream`.
The `DFSOutputStream.close` flushes its internal buffer, queues any packet currently being built, and adds an empty packet to the sending queue which will indicate to the datanode that the block is complete.
At this point, the `DFSOutputStream` waits for all packets to be sent and acknowledged.
Once this is done, it calls `DFSClient.complete` which sends a `complete` RPC call to the namenode, and calls `DFSClient.endFileLease` that removes the file from the `filesBeingWritten` map. 

## Namenode
On receiving the `complete` RPC, the namenode starts a complete file transaction.
After acquiring the locks on the database checks that the lease for the file is still held and commits the last block, marking it complete if the required number of replicas is satisfied.
After committing the block, the corresponding `InodeUnderConstruction` is finalized by removing the lease and storing the new modification time in the metadata database.

## Datanode
Upon closing, the client might flush the last packets and send a special empty packet to terminate the block, unless this has already happened (if the last write already completed the last block).

## Tables altered
- INode table, locks the row corresponding to the file (`WRITE`).
- Lease table, just the row corresponding to the current client (holder).
- Lease path, (`WRITE`).
- Block replica (RE), block corrupt replica (CR), block excess replica (ER), block under replicated (UR), block replica under construction (UC), invalidated block (IV)