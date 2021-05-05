**Secondary Storage Management**

Disk Structure

-Disks are stored in multi-platter disk packs


Structure of a multi-platter disk pack

-Each platter is divided into several tracks.

-Each track has several sectors. Each platter has two surfaces.

-A cylinder is the set of tracks, which are at the same track position on all disk surfaces. 

-The numbers of bytes/sector, tracks/platter, and sectors/track vary among disk types.

-To access a sector one must know the drive number, track/cylinder, surface, and sector.

-A sector is the smallest data section that can be read/written to a block device.


Disk performance parameters

-To efficiently use a disk an operating system needs to have a fast access time and disk bandwidth.

-Disk bandwidth: the total number of bytes transferred, divided by the total time between the first request for service and the completion of the last transfer.

-Access time is composed of seek time, latency time, transfer time, and the time it takes to electronically switch to the right surface.

Calculating Access Time

-Seek Time: Time taken to move the read/write head to the required track/cylinder 

-Latency Time: The time taken for the disk to spin around so that the required sector is under the head

-Transfer Time: the Time taken to perform the data transfer between disk and main memory.

Free Space List

-the free space list keeps track of the space left or removed when files are deleted or created.

Linked List

- A pointer is kept to the first free block which points to the next free block, and so on to the last free block which points to NULL. 

Disk Space Allocation Methods 

Contiguous Allocation

-in contiguous allocation, each file is allocated contiguous disk blocks.

-the main problem of contiguous allocation is that you need to know the file size for it to work.

Chained/Linked Allocation

-in chained allocation, the disk space is allowed to be allocated randomly which makes finding space for files easy.

-The main issue with this type of allocation is that access is problematic as you can only access it through sequential access.

Indexed Allocation

-an indexed allocation, allows you to have easy access while still having many of the strengths of chained allocation. 

-This works through an index block which contains an array.

