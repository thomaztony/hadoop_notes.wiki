In essence MapReduce works by repeatedly sorting and merging data that is streamed to and from disk at the transfer rate of the disk.

A relational database that operates at the seek rate of the disk (seeking is the process of moving the disk's head to a particular place on the disk to read or write data). 

So why is this interesting? Well, look at the trends in seek time and transfer rate.

Seek time has grown at about 5% a year, whereas transfer rate at about 20%. So it pays to use a model that operates at the transfer rate. This is what MapReduce does.

I(Tom White) first saw this observation in Doug Cutting's talk, with Eric Baldeschwieler, at OSCON last year, where he worked through the numbers for updating a 1 terabyte database using the two paradigms B-Tree (seek-limited).

"... programmers have to start thinking of the disk as a sequential device rather than a random access device" - Jim Gray

"Disks have become tapes." (Quoted by David DeWitt.) 

But even the growth of transfer rate is dwarfed by another measure of disk drives - capacity, which is growing at about 50% a year. 

David DeWitt argues that since the effective transfer rate of drives is falling we need database systems that work with this trend - such as column-store databases and wider use of compression (since this effectively increases the transfer rate of a disk). Of existing databases he says:

Already we see transaction processing systems running on farms of mostly empty disk drives to obtain enough seeks/second to satisfy their transaction processing rates

(Replace - "transaction processing" with MapReduce and "seeks" with transfers) -- courtesy Tom White.

Already we see MapReduce systems running on farms of mostly empty disk drives to obtain enough transfers/second to satisfy their MapReduce rates.







