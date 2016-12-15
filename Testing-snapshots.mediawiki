==Basic overlayfs snapshots testing==

===Setup unionmount testsuite===
Clone the enhanced unionmount-testsuite sources from [https://github.com/amir73il/unionmount-testsuite.git github].

To setup overlayfs snapshots over tmpfs, run:
<pre>
# mkdir -p /base /lower /upper /backup /snapshot /mnt
# ./run --sn --set-up
# mount |tail -7
lower_layer on /base type tmpfs (rw,relatime)
lower_layer on /lower type tmpfs (rw,relatime)
lower_layer on /upper type tmpfs (rw,relatime)
backup on /backup type tmpfs (rw,relatime)
overlay on /snapshot type overlay (rw,relatime,lowerdir=/lower,upperdir=/upper/0,workdir=/upper/work)
overlay on /backup/snapshot type overlay (ro,relatime,lowerdir=/backup/base:/snapshot,redirect_dir=on)
snapshot on /mnt type snapshot (rw,relatime,snapshot=/snapshot,upperdir=/lower,redirect_dir=on)
</pre>

* /base is the common file system for /lower and /upper
* /lower and /upper are bind mounts into /base
* /lower contains an initial setup of files and dirs for the different tests
* /upper contains empty upper layer 0 and works dir
* /backup is another tmpfs. /backup/base is empty.
* /backup/full contains a full copy of the setup in lower before the tests begin
* /snapshot is the "current" snapshot (/lower + /upper)
* /backup/snapshot is the "first" snapshot ((no older upper layers) + "current" /snapshot)
* /mnt is the overlayfs snapshot mount where every change in /lower triggers COW to /upper/0

===Run overlayfs single snapshot tests===
To execute all unionmount tests with a single overlayfs snapshot, run:
<pre>
# time ./run --sn
***
*** ./run --sn --ts=0 open-plain
***
TEST open-plain.py:10: Open O_RDONLY
 ./run --open-file /mnt/a/foo100 -r -R :xxx:yyy:zzz
 ./run --open-file /mnt/a/foo100 -r -R :xxx:yyy:zzz

...

TEST impermissible.py:75: Impermissible utimes
 ./run --utimes /mnt/a/rootfile104 -B -E EACCES
 ./run --utimes /mnt/a/rootfile104 -B -E EACCES
 ./run --utimes /mnt/a/rootfile104
 ./run --open-file /mnt/a/rootfile104 -r -R :xxx:yyy:zzz
2.06user 9.46system 0:35.75elapsed 32%CPU (0avgtext+0avgdata 24520maxresident)k
0inputs+0outputs (0major+619086minor)pagefaults 0swaps
# dmesg |tail -n 50
</pre>

''dmesg'' output will give you a sense of what was going on while the test was running.

===Run overlayfs multiple snapshots tests===
To execute a specific test (e.g. mkdir) with a up to 10 overlayfs snapshots, run:
<pre>
# ./run --sn=10 mkdir
***
*** ./run --sn=10 --ts=0 mkdir
***
TEST mkdir.py:10: Create directory
...
# dmesg |tail -n 50
</pre>

''dmesg'' output will give you a sense of what was going on while the test was running.
Every time that a new directory is created the testsuite takes a new snapshot and 
mounts the "current" (/snapshot) and "first" (/backup/snapshot) overlay mounts with an extra
/upper layer. For example:

<pre>
TEST mkdir.py:114: Create directory over dangling sym
mount -t overlay overlay /snapshot -olowerdir=/lower,upperdir=/upper/4,workdir=/upper/work
mount -t overlay overlay /backup/snapshot/ -oro,lowerdir=/backup/base:/upper/0:/upper/1:/upper/2:/upper/3:/snapshot
</pre>

'''NOTE''' that if you try to execute all the tests with multiple snapshots (i.e. run --sn=10), the test will run until it hits the known issue of [https://github.com/amir73il/overlayfs/issues/1 directory rename and multiple snapshots].

==Advanced overlayfs snapshots testing==
===Download and build xfsprogs with XFS reflink support===
Clone the latest xfsprogs sources from [https://github.com/amir73il/xfsprogs.git github].

Build and install the latest xfsprogs with XFS reflink support.

===Setup overlayfs snapshot mount over XFS with reflink support ===

Following example creates a test volume named 'lower_layer' formatted with XFS with reflink support:
<pre>
# lvcreate -n lower_layer -L 5g ssd
# mkfs.xfs -m rmapbt=1,reflink=1 /dev/mapper/ssd-lower_layer 
meta-data=/dev/mapper/ssd-lower_layer isize=512    agcount=4, agsize=327680 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=0, rmapbt=1, reflink=1
...
# echo /dev/mapper/ssd-lower_layer /base xfs noauto >> /etc/fstab
</pre>

'''NOTE''' that the name of the volume must end with 'lower_layer' as this is how the testsuite setup recognizes this mount.

To cleanup old tmpfs mounts and setup overlayfs snapshots over the newly created test volume, run:
<pre>
# umount /mnt /snapshot /backup/snapshot /backup /lower /upper /base
# ./run --sn --set-up
# mount |tail -7
/dev/mapper/ssd-lower_layer on /base type xfs (rw,relatime,attr2,inode64,noquota)
/dev/mapper/ssd-lower_layer on /lower type xfs (rw,relatime,attr2,inode64,noquota)
/dev/mapper/ssd-lower_layer on /upper type xfs (rw,relatime,attr2,inode64,noquota)
backup on /backup type tmpfs (rw,relatime)
overlay on /snapshot type overlay (rw,relatime,lowerdir=/lower,upperdir=/upper/0,workdir=/upper/work)
overlay on /backup/snapshot type overlay (ro,relatime,lowerdir=/backup/base:/snapshot,redirect_dir=on)
snapshot on /mnt type snapshot (rw,relatime,snapshot=/snapshot,upperdir=/lower,redirect_dir=on)
</pre>

The testsuite setup recognizes the fstab entry for /base and mounts it as the common file system for /upper and /lower instead of mounting a tmpfs.