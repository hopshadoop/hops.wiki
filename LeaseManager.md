The `LeaseManager.Monitor` daemon thread periodically iterates through all leases in the database, removing the ones that have expired.
Leases have a soft and a hard limit.
Once the soft limit is expired, other clients may take over the lease.
Once the hard limit has expired, the lease is removed.