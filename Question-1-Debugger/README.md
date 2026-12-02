# Question 1: IDE Setup and Debugging
Remote Debugging: Multicore vs Distributed Cluster
MPJ Express supports debugging parallel applications in multicore and cluster configurations.
Multicore Mode
In multicore mode, multiple MPJ processes execute on one computer. The debugger connects to the local process through a host socket port, such as localhost:8000. A debugging port is provided through the MPJ Parameters configuration.
Distributed Cluster Mode
In distributed cluster mode, MPJ processes execute across multiple computers. Each process needs a debugging connection using its host address and port. MPJ Express uses an mpjdev.conf configuration file to store the IP addresses, process ranks and debugging ports. The MPJDebug plugin reads this file and connects to the individual remote processes. When multiple processes run on the same computer, they must use different ports to avoid an address-already-in-use error. The same port can be reused on different computers.
Working Directory State Partition Error
A known MPJ Express cluster problem occurs when the runtime detects an incorrect working directory. For example, it may try to access /state/partition1/home/..., even when that directory does not exist on the compute node.
Solution:
Use the -wdir option when launching the MPJ Express application to specify the correct working directory.
Example:
mpjrun.sh -np 4 -dev niodev -wdir /export/home/aamir/projects/mpj-user/ HelloWorld
The specified directory must exist and be accessible on the compute nodes. This helps MPJ Express locate the Java application and its required files.
