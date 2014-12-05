A service is a process with a defined contract consisting of RPC calls and publications. Typically, it manages a narrow set of domain specific functionality and state. Martin Fowler has an excellent description of [Microservices](http://martinfowler.com/articles/microservices.html) that well worth reading.

In a tetrapod cluster, we run a set of the core tetrapod services, and a set of our application services that communicate with one another over TCP/IP Sockets.

A tetrapod service is a special core service that manages services in the system, provides message routing, distributed services, and load balancing of client connections.

Application Services define their contracts in a [simple language](def-format-documentation) (much like Thrift or ProtocolBuffers), and all tetrapod code-generates all of the marshalling and dispatching for all the targeting languages and platforms. As a service author, you need only define your RPC and Messages, and implement the RPC handlers, and message triggers. 


### Service States

Services have a number of status states, all of which define limitations on their availability. Tetrapods will intelligently route requests to available services.

####STARTING
   A service starts in this state and must exit the starting state when it is done initializing and has confirmed it's dependencies are all available.

####RUNNING
   The running state is the nominal available state of a service. It is active and processing requests.

####PASSIVE
   The running state of an active/passive service in passive mode.  A service in passive mode is not servicing requests but is standing by and ready to go into RUNNING if the active service of its type is killed or paused.

####PAUSED
   The service has been manually paused by an administrator. In the paused state, a service should gracefully discontinue service. It will not be forwarded new requests, but should wrap up handling any ongoing work. This is typically used for gracefully retiring a service when decommissioning or upgrading the service.

####BUSY
   The service enters the busy state when it has to do a task that precludes it from normal operations, such as reading or writing a large snapshot, etc... 

####OVERLOADED
   If the service is taking too long to respond to requests, it will enter the overloaded state, thereby shifting load away from the overwhelmed service.

####GONE
  If the cluster has lost connectivity with the service it is flagged as gone.

####FAILED
  If the service has encountered a terminal state, it will enter the failed state.

####STOPPING
  When the service is gracefully terminating and leaving the cluster (either shutting down, or restarting in order to upgrade), we enter the stopping state. 