Write File Operation
When a client invokes a `write` operation on a stream returned by `FileSystem.create` (see [[ create | Operation: Create ]] for more), the data is buffered in **packets** which are then sent to the pipeline of _datanodes_ (this is accomplished in the `DFSOutputStream.DataStreamer` class).
Many packets are assembled on the _datanode_ to create a **block**.
When the current block is full, the client will contact the _namenode_ to initiate the creation of a new block.

![write operation chart](http://i.imgur.com/0yithLt.png)

## On the client
when a file is opened or created, the user receives an output stream for writing.
This output stream (`DFSOutputStream`) packs written bytes into packets (or chunks). 
Upon a call to the `write` method of the output stream, data is either packed into an existing packet or a new packet is created.
When a packet is complete (contains a set amount of data), it is moved to the `dataQueue` and the next write will create a new one to accumulate data in.
A block is transmitted as multiple packets.
Before writing a block, the client must know which _datanode_ to write to, so `DFSOutputStream` sends an `addBlock` RPC message to the _namenode_, which returns a `LocatedBlock`.
The `LocatedBlock` contains addresses of all _datanodes_, provisioned by the _namenode_, to store the block.
Since packets are written to _datanodes_ in a pipeline (`Client -> DN1 ->DN2 -> ... `) the Client must wait for all packets in a block to be acknowledged in the order they were sent before starting a new block.
To do this, the `DFSOutputStream` maintains two packet queues: `dataQueue` and `ackQueue`. 
A packet to be sent, is moved from the `dataQueue` to the `ackQueue` and then written the socket.
When the last packet in a block has been sent, we wait for acknowledgements for all packets in the `ackQueue` before we request locations (_datanodes_) for a new block.

## On the namenode
when a call to `addBlock` is received, it triggers the creation of a new block and the allocation of _datanodes_ to handle its storage.
This also associates the new block with the file `INode`.
The code also handles cases where a client already tried to obtain a new block and then failed, so the last block for the file is empty.
In that case, the last block is returned instead, along with the previously allocated _datanodes_.
On the _datanodes_ the execution depends on the position of the specific _datanode_ in the pipeline.
For all _datanodes_ packets are received one by one and appended to the partial block on disk.
The partial checksum stored alongside is also updated.
They are also sent to the next _mirror datanode_ in the pipeline and added to the `ackQueue` of the current _datanode_.
When the last mirror _datanode_ of the pipeline receives the packet, it waits for it to be written to the local filesystem and then sends an acknowledgment back through the pipeline.
When it receives an acknowledgment from the next mirror in the pipeline, every _datanode_ builds a `PipelineAck` message containing all the acknowledgments of the previous nodes and adds its own as the first.
This packet is sent back through the pipeline until it reaches the client that initiated the connection.