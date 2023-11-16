# Combine Ports

The use of three ports for SPDP, SEDP, and DATA complicate the implementation and deployment of the RtpsRelay.
Combining these into a single port will require refactoring the transport framework.

# (Secure) TCP option

Allow clients to make (secure) TCP connections to the RtpsRelay.
This will require refactoring the transport framework.

# Using topic names in tandem with partitions

The RtpsRelay forwards messages within the clusters on the basis of matching partitions between the clients.
This scheme should be extended with topic names to make the routing more intelligent.

# Clean up statistics reporting

This task has two goals.
First, clean up and simplify the code.
Second, make it so the RtpsRelay so that an operator could monitor (bill) specific clients.
Along these lines, a participant in the relay domain could read and persist the statistics.

* Combine the statistics structures until two remain:  Relay Statistics and Participant Statistics.
  It may be possible or useful to combine the Participant Statistics with Participant Status.

* Publish the Relay Statistics on the required interval.

* Publish participant statistics
  * When the participant is removed from the relay
  * When the time from the last publish exceeds a threshold
  * When the Relay is shutting down

# Implement "plugins" that allow cluster formation without the multicast repeater
 
The multicast repeater is clunky from an operations perspective.
The same functionality should be implemented in the RtpsRelay to simplify deployment.

# Cluster federation

Design and implement a scheme that allows multiple RtpsRelay clusters to federate.
This would be a welcome addition for geographic distribution, load balancing, fault-tolerance, and redundancy.
One challenge is to efficiently route messages between the clusters and minimize chatter.

# Efficient discovery

The goal is to make discovery using the RtpsRelay as efficient as the InfoRepo.
There are two scenarios to consider assuming a full mesh where every participant interacts with every other participant.

First, consider a "relay only" scenario where all messages are exchanged via the relay.
The current approach of traditional RTPS discovery results in the n^2 traffic all flowing through the relay.
Theoretically, each participant should send its publications and subscriptions once (to the relay).
It should then receive matching publications and subscriptions from the relay.
The inter-relay communication necessary to accomplish this will probably need to use RPC (perhaps DDS RPC) which in turn would benefit from better publisher-side content filtering.

Second, consider a "relay assist" scenario where participants are using the RtpsRelay but can still exchange messages directly (or perhaps through ICE).
This may result in a mode where the RtpsRelay only distributes SPDP messages.

# Improve efficiency through batching

The `handle_input` and `handle_output` methods in a handler process a single message.
Processing a batch of messages would be more efficient as it would reduce the overhead for the reactor event loop.
Ideally, the handlers would process until EWOULDBLOCK and not hold locks that block other threads.

# Improve efficiency through multithreaded design

The relay opens 3 pairs of sockets for horizontal/vertical SPDP/SEDP/DATA.
There is input and output on each socket.
Thus, the performance of the relay could improve by replacing the single thread with 12 threads dedicated to IO.
The possible drawback is contention between the threads since there are many shared data structures.
This design would be synchronous and not use the reactor.
