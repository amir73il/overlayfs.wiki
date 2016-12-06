== Bugs ==


* Taking a new snapshot requires un-mounting the writable mount
* Taking a new snapshot requires un-mounting the read-only snapshot mounts
* Snapshot consolidation (delete/merge) is not yet implemented

== Testing ==
* Write xfstests to cover all overlayfs [[non standard behavior]] issues
* Run performance benchmarks on writable mount to prove low overhead
* Run stress tests with concurrent file system operations on writable mount to prove race free and low locks contention overhead
* Run stress tests with concurrent access to the same file/dir in writable mount and in read-only snapshot to prove race free and low locks contention overhead