**Storage Methods**

Contiguous Allocation 

-the method that the basic file system uses to place thelogical file blocks onto the physical medium.

Linked List Allocation

-when each file block on a disk is associated with a pointer to the next block. 

-the main advantage of linked list allocation is that files can grow dynamically with the incremental allocation of blocks.

Segment Based Allocation

-this method uses a segment table to allocate multiple regions of contiguous blocks. 

-the file header points to a table of begin-block and end-block pairs.  

-it allows you to break the allocation into a number of contiguous disk regions, while also  still permiting contiguous allocation to reduce disk seek time. 

Indexed Allocation

-this method uses an index to directly track the file block locations.

-The user declares the maximum file size, and the file system allocates a file header with an array of pointers big enough to point to all file blocks.

Multilevel Indexed Allocation

-the main difference between this and normal indexed allocation is that instead of pointing to just file blocks it can point to index blocks aswell.

-used by linux

Inverted Allocation

-allocates a disk block by hashing the file block content to a disk block location

