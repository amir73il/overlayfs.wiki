Overlayfs snapshots project is developed by [http://www.ctera.com/ [CTERA Networks](http://www.ctera.com/)].  
The project's current status is POC.

== Requirements ==
* Incremental read-only snapshots of directory sub-tree
* Independent of underlying local file systems
* Snapshots use available file system disk space
* Snapshot deletion automatically frees up disk space
* Minimal performance overhead to file system operation in the writable mount
* File access to read-only snapshots may be slower then direct file system access
* Take new snapshot in O(1) time and disk space
* No upper limit on number or size of snapshots

== Documentation ==

=== Users ===

* [[FAQ]]
* [[Getting started]]
* [[Known issues]]

=== Developers ===

* [[Technical overview]]
* [[Diagrams]]
* [[User-kernel API]]
* [[TODO]]

== Source Code ==
The latest overlayfs snapshot patches are available on [https://github.com/amir73il/linux github].

== Testing ==
