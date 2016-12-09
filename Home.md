# K2HFTFUSE [![To Japanese](https://github.com/yahoojapan/k2hftfuse/wiki/images/en.png)](Home_jpn)
K2HFTFUSE (File transaction by FUSE-based file system) is a system that realizes safe and fast files and messages transfer at low cost.

K2HFTFUSE is a virtual file system based on [FUSE（Filesystem in Userspace）](https://github.com/libfuse/libfuse), which enables fast files and messages transfer.  
You can transfer files and messages simply by only writing the file to the virtual file system provided by K2HFTFUSE.  
Just output files and messages to the file which is in mounting point by K2HFTFUSE without changing the existing program, you can transfer them.  
For example, you do not change the existing program at all, and log file aggregation can be fast and safe.

There is [fluentd](http://www.fluentd.org/) as a system(program) similar to the function of K2HFTFUSE.  
K2HFTFUSE is a system that can perform transfer at high speed and safely even compared with fluentd.

K2HFTFUSE transfers this data when writing data for one line as a text file.  
In addition to this, you can transfer not only text but also binary data and messages.  
And K2HFTFUSE can perform filtering and specified processing on the data to be transferred.

## Background
In addition to web services, it is necessary to aggregate log files and data etc. as usual.  
To aggregate large logs, use a system built with [Kafka](https://kafka.apache.org/) + [Storm](http://storm.apache.org/), or use a system built with fluentd on a small scale.  
K2HFTFUSE was developed to transfer data that is as simple as fluentd and fast and safe like Kafka + Storm, using the same product library/system([FULLOCK](https://github.com/yahoojapan/fullock/), [K2HASH](https://github.com/yahoojapan/k2hash/), [CHMPX](https://github.com/yahoojapan/chmpx/), [K2HTPDTOR](https://github.com/yahoojapan/k2htp_dtor/)).  
K2HFTFUSE is based on libfuse(FUSE) and using a library/system of our product, it became a system with high performance, availability and scalability.

## Overview
The figure below shows data(files and messages) transfer using K2HFTUFUSE.

![Overview](https://github.com/yahoojapan/k2hftfuse/wiki/images/k2hftfuse_overview.png)

K2HFTFUSE system is a FUSE derived program using libfuse (FUSE).  
The data (files/messages) transferred by the K2HFTFUSE program can be received by the K2HFTFUSESVR program and can be aggregated at the transfer destination.  
If the data to be transferred is text(log file, etc), transfer is performed on a line-by-line basis.

By using FUSE, it is unnecessary to change the program of the transfer source, and transfer can be done just by mounting the directory of the output file (log file) by FUSE.  
Therefore, there are no barriers to introduction into existing systems, and it can be introduced easily like fluentd.

K2HFTFUSE can freely configure multiple transfer sources and multiple transfer destinations.  
You can also aggregate data(files/messages) from multiple sources into one source server.  
And you can prepare multiple transfer destination servers, distribute transfer, or multicast forwarding.  
This communication control is a function realized by our product system(CHMPX).

"K2H" of the prefix of the name of K2HFTFUSE means K2HASH.  
K2HASH is the KVS (NoSQL) library provided by our product.  
K2HFTFUSE is a system using K2HASH.

By using the K2HASH library, K2HFTFUSE can provide queuing of data(files/messages) to be transferred.  
Then when transfer delay occurs due to communication disconnection or high load of the transfer destination server, transfer data is queued and establishment to lost is low.

## Feature

### Source and Destination Components
Connection management between the transfer source and transfer destination is managed by CHMPX as described above.  
CHMPX is communication middleware that provides connections between hosts using Socket and provides transparent communication between programs on the host.  
K2HFTFUSE connects as follows(as an example).

![Flow](https://github.com/yahoojapan/k2hftfuse/wiki/images/k2hftfuse_flow.png)

K2HFTFUSE transfers the data to be transferred to the transfer destination according to the connection.  
And it can be transferred to any single host, a specific host, all hosts(broadcast).  
These are provided by CHMPX.  
If the destination host fails and can not send data, it can be automatically transferred to the secondary host.  
Therefore, K2HFTFUSE can transfer instantaneously and make it strong against failure tolerance.

### Multistage transfer
K2HFTFUSE can transfer not only one stage but also multiple stages.

![Multistage](https://github.com/yahoojapan/k2hftfuse/wiki/images/k2hftfuse_mstage.png)

By using a multistage structure, it is possible to further aggregate data aggregated at each colo(data center).

### Reliability
Data integrity and reliability are described below.

When K2HFTFUSE is written at the transfer source, data is queued once to K2HASH on the local system.  
Queued data is immediately sent to the transfer destination by CHMPX if the communication status is normal.  
If it can not communicate with the transfer destination host, transfer of the queued data is restarted when communication is restored.

![Queuing](https://github.com/yahoojapan/k2hftfuse/wiki/images/k2hftfuse_queue.png)

If the mount point by K2HFTFUSE is umounted, it will be output to the local file below the mount point.  
By preparing the output file in advance below the mount point you can also correspond at umount.  
You can send this local file manually before re-mount by K2HFTFUSE.

### Custom Processing
You can simply transfer files and messages using K2HFTFUSE.  
You may want to add your own processing or modifying before and after the transfer.  
K2HFTFUSE can output to a local file on sender host, relay host, destination host, and can call and process an external plug-in program.

You can make these settings in the configuration of K2HFTFUSE and K2HFTFUSESVR.  
For example, K2HFTFUSE can start an external program and process the written data.

External programs started as plug-ins are connected with K2HFTFUSE or K2HFTFUSESVR with stdin by PIPE.  
If you are concerned about performance, you can create a program like K2HFTFUSESVR.  
In that case, you can refer to the source code [k2hftfusesvr.cc](https://github.com/yahoojapan/k2hftfuse/blob/master/src/k2hftfusesvr.cc).

### Filtering and Attributes
If you transfer data, you will want to filter the transfer.  
For filtering, transfer only when matching to a specific character string, or not want to transfer specific data only.  
You can configure filtering in the configuration of K2HFTFUSE.

Also, when aggregating data from multiple transfer sources, you may need to know from what host, when data is written.  
The data transferred by K2HFTFUSE includes attributes which are the transfer source host name, process(thread) ID, and time at wringing.  
After receiving the data on the transfer destination host you can decide what to use the attached information and how to process the attached information.

### About Performance
The following is the result of a simple performance measurement.

We measured the performance with 4 VM as the transfer source host and 1 VM as the transfer destination host.  
Each host is a virtual machine of 2 core CPU * 4GB memory, and it is provided by Hypervisor(Xeon E5-2650L v3 1.80GHz(24 cores, 48 threads) / 503GB / 300GB RAID-1).

On the transfer source the program writes to the file (file under the mount point of K2HFTFUSE), and K2HFTFUSESVR outputs all the data received on the transfer destination host to the local file(ext4).  
The data to be transferred is a text file, and we tried several bytes per line.

| Data length per line(bytes) | (lines / second) |
|:-----------|------------:|
| 4096   | 20766       |
| 1024   | 158112       |
| 128    | 292382       |
| 10     | 475638       |

In the case of 1 row 4 KB, the transfer rate of 20,000 lines/sec has been measured.  
In the case of 1 line of 10 bytes, the transfer rate was about 500,000 lines/sec.  
The network of the test environment is 1 Gbps, and it seems that the network of the test environment is the upper limit.  
If we can have opportunities for reporting at a later date, we will release more detailed measurement results.
