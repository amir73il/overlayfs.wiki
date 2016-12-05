NEXT3(R) is a flavor of the widely used Ext3 file system with built-in support for snapshots. 
Developed by [http://www.ctera.com/ CTERA Networks], NEXT3 is licensed under the GPL.

== Features ==
* Backward and forward compatible with Ext3
* Incremental, volume level, read-only snapshots
* Snapshots use available file system disk space
* Snapshot deletion automatically frees up disk space
* Retains Ext3 stability including journaling and fsck
* Minimal performance overhead (in average usage scenarios)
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
