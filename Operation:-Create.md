# Create Operation
The create file operation creates the metadata for a new file on the _Namenode_. The create operation returns a stream where data can be written. To operate on any file, the _Namenode_ requires the client to hold a lease (basically a lock). The create file operations also takes care of acquiring said lease from the _Namenode_ and renews it at regular intervals.

```java
FileSystem hdfs = FileSystem.get( … );
Path file = new Path("hdfs://.../some/file.txt");
OutputStream os = hdfs.create(file);
```

The generated `OutputStream` can now be used to write data to the file in the distributed filesystem.
More information can be found at the [[write page | Operation: Write]].

## Happy Path

![Create operation RCP messages](http://i.imgur.com/JI2Y3Gd.png)

## Client
On the client, this triggers a call to `DFSClient.create` which returns a `DFSOutputStream`, starts its worker thread, and instructs a background thread to acquire and periodically renew the lease.
Specifically, the call to `DFSOutputStream.newStreamForCreate` will return a new instance of `DFSOutputStream` and start the `DFSOutputStreamer.streamer.run` method in a new thread. The constructor for `DFSOutputStreamer` actually performs the RPC against the namenode to request the creation of the file metadata `namenode.create( … )`. 
After the new output stream instance is created, a call to `beginFileLease(src, stream)` starts the background thread to acquire and renew leases if it is not running or it expired, and then adds a mapping between the file path and the stream to a in-memory map, `DFSClient.filesBeingWritten`. Note that a renew RPC call, which is executed periodically and asynchronously from the lease renewal thread, renews the lease for all files being written on this client `RPC: namenode.renewLease(clientName);`.

## Namenode
On the _Namenode_ the RPC call is handled by `NamenodeRpcServer.create`. This method calls `namesystem.startFile` and returns the metadata of the newly created file. `startFile` wraps the internal create call with code to properly lock rows on the NDB database and then calls the primitive that creates the file, `startFileInt`. This method creates a permission checker, then starts the local file using `startFileInternal` and then returns the information about the file. `startFileInternal` checks the flags to ensure that the file can be created, overwritten or appended to. If the flags indicate append, then the function checks and retrieves the lease, then returns the already existing file. Otherwise it calls `dir.addFile( … )` to create the file in the parent directory and creates the lease, if necessary. If the flags indicate overwrite, the function deletes the old file, and then proceeds as if there was no file.

## Tables affected: 
* INode table, locks the row corresponding to the file and its parent (`WRITE_ON_TARGET_AND_PARENT`).
* Block table `BlockLock` (lock all blocks??)
* Lease table, just the row corresponding to the current client (holder).
* Lease path, not a real lock (READ_COMMITTED) [just to load data in the context?]
* Block replica (RE), block corrupt replica (CR), block excess replica (ER), block under replicated (UR), block replica under construction (UC), pending blocks (PE), invalidated block (IV)