root@localhost:~# sudo dd if=/dev/sdb of=/dev/sdc bs=512 count=5242880
263923+0 records in
263923+0 records out
135128576 bytes (135 MB, 129 MiB) copied, 33.9808 s, 4.0 MB/s
850889+0 records in
850889+0 records out
435655168 bytes (436 MB, 415 MiB) copied, 117.102 s, 3.7 MB/s
1474165+0 records in
1474165+0 records out
754772480 bytes (755 MB, 720 MiB) copied, 220.033 s, 3.4 MB/s
2047967+0 records in
2047967+0 records out
1048559104 bytes (1.0 GB, 1000 MiB) copied, 316.199 s, 3.3 MB/s
3117071+0 records in
3117071+0 records out
1595940352 bytes (1.6 GB, 1.5 GiB) copied, 510.782 s, 3.1 MB/s
4154741+0 records in
4154741+0 records out
2127227392 bytes (2.1 GB, 2.0 GiB) copied, 690.1 s, 3.1 MB/s
5242880+0 records in
5242880+0 records out
2684354560 bytes (2.7 GB, 2.5 GiB) copied, 886.476 s, 3.0 MB/s
root@localhost:~# gdi
gdialog  gdisk    
root@localhost:~# gdisk /dev/sdc
GPT fdisk (gdisk) version 1.0.3

Warning! Disk size is smaller than the main header indicates! Loading
secondary header from the last sector of the disk! You should use 'v' to
verify disk integrity, and perhaps options on the experts' menu to repair
the disk.
Caution: invalid backup GPT header, but valid main header; regenerating
backup header from main header.

Warning! One or more CRCs don't match. You should repair the disk!

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: damaged

****************************************************************************
Caution: Found protective or hybrid MBR and corrupt GPT. Using GPT, but disk
verification and recovery are STRONGLY recommended.
****************************************************************************

Command (? for help): v

Caution: The CRC for the backup partition table is invalid. This table may
be corrupt. This program will automatically create a new backup partition
table when you save your partitions.

Problem: The secondary header's self-pointer indicates that it doesn't reside
at the end of the disk. If you've added a disk to a RAID array, use the 'e'
option on the experts' menu to adjust the secondary header's and partition
table's locations.

Problem: Disk is too small to hold all the data!
(Disk size is 30031250 sectors, needs to be 30720000 sectors.)
The 'e' option on the experts' menu may fix this problem.

Problem: GPT claims the disk is larger than it is! (Claimed last usable
sector is 30719966, but backup header is at
30719999 and disk size is 30031250 sectors.
The 'e' option on the experts' menu will probably fix this problem

Partition(s) in the protective MBR are too big for the disk! Creating a
fresh protective or hybrid MBR is recommended.

Identified 5 problems!

Command (? for help): x

Expert command (? for help): e
Relocating backup data structures to the end of the disk

Expert command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdc.
The operation has completed successfully.
root@localhost:~# umount /dev/sdc
umount: /dev/sdc: not mounted.
