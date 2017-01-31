HopsFS is a fork of _Apache HDFS_ that aims to substantially increase performance by storing all filesystem metadata on a high-performance, in-memory database called [MySQL Cluster](https://www.mysql.com/products/cluster/).

## Database integration

In Apache HDFS, the locks are coarse-grained, every worker thread requires a lock to the whole filesystem to operate.
Because HopsFS uses a database as the backend it can lock only the data it needs, allowing more worker threads to operate in parallel.
In HopsFS every operation is handled in a transaction `HopsTransactionalRequestHandler` wraps the original Apache HDFS code to allow it to use the database as metadata store, instead of in-memory data structures.

```java
// This is an example from create file
new HopsTransactionalRequestHandler(HDFSOperationType.START_FILE, src) {
  @Override
  public void acquireLock(TransactionLocks locks) throws IOException {
    // ...
  }

  @Override
  public Object performTask() throws IOException {
    // ..
  }
}.handle(this);
```

To increase scalability and reduce the number of round-trips to the database, every operation in the filesystem transparently manipulates a copy of the appropriate tables that is maintained by the `EntityManager ??? TODO: check if in TransactionHandler`.
This table cache allows the client to read, and modify data as if it was communicating with the database directly but without causing any network activity.
Row-level locking guarantees that no other process is modifying the same data, while its in-memory copy is being altered.
The transactional request handler operates in two conceptual stages: locking and task execution.
The locking phase is used to lock the required rows and populate the cache with the data necessary for the operation requested by the remote procedure call.
During the locking phase, if data is not present in the cache, it will be read directly from the database.
Once the locking phase completes, no more access to the database is allowed until the final commit after task execution has completed.
The task execution phase runs the operation that was originally implemented in Apache HDFS but it interacts with the cache set up by the `TransactionHandler` instead of its in-memory data structures.
The operations allowed on the cache are `find`, `findList`, and `update`.
All the alterations to the state are recorded so that they can be saved in the database once the operation completes.
Given that the code may interact with one or more tables, the cache contains a separate object for every table retrieved during the locking phase.