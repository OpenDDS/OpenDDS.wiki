# Secure the Relay Participant

Apply DDS Security to the Relay Participant.
The Application Participant is already set up for security.

# Replace horizontal ports with topics

Converting the horizontal ports to topics solves two problems.
First, the header that is added to the horizontal messages would no longer cause issues where large messages result in UDP fragmentation which is not universally supported.
Instead, the header + message would be subject to fragmentation at the RTPS level.
Second, DDS security can be applied to the horizontal messages which would allow RtpsRelay instances to communicate over untrusted networks.

The horizontal ports can be replaced with DDS topics.
Each instance would create a topic and reader for receiving.
Each instance would create multiple topics and writers for sending.
Alternatively, publisher-side content filtering would make this relatively simple.

# Combine Ports

The use of three ports for SPDP, SEDP, and DATA complicate the implementation and deployment of the RtpsRelay.
Combining these into a single port will require refactoring the transport framework.

# (Secure) TCP option

Allow clients to make (secure) TCP connections to the RtpsRelay.
This will require refactoring the transport framework.

# Using topic names in tandem with partitions

The RtpsRelay forwards messages within the clusters on the basis of matching partitions between the clients.
This scheme should be extended with topic names to make the routing more intelligent.

# Matched-based routing

If the RtpsRelay gains the ability to compute writer-reader matches, then the partition-based routing scheme can be abandoned.
Assume that a local entity (writer or reader) is matched against a remote entity (reader or writer) and the relay hosting the remote is recorded with the match.
The result, then, is a triple: (local entity, remote entity, remote relay id).
A received message needs to be forwarded to relevant remote entities through the remote relay.

For federation, the remote relay may be in another cluster.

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

Our current approach to running OpenDDS with RTPS in the cloud and other environments where SPDP doesn’t work is to run the InfoRepo or RtpsRelay.
The RtpsRelay itself needs help from the multicast repeater to form a cluster.
A cleaner approach that simplifies deployment would be to create a set of Discovery Helper plugins that can either help or replace SPDP.
The first four should be helpers for the following environments:
* GCP
* Azure
* AWS
* Kubernetes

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

# InfoRepo Replacement

## Introduction

One of the goals for OpenDDS 4 is to remove the InfoRepo on the assumption that the RtpsRelay provides comparable support for discovery.  The purpose of this document is to
1. Outline the design of a minimal replacement for the InfoRepo
2. Outline shortcomings in the RtpsRelay that could or should be addressed for OpenDDS.

Using the InfoRepo and TCP transport is a common setup for OpenDDS.  Switching to RTPS UDP for discovery, transport, and relay connectivity could adversely affect users in environments where UDP and/or multicast is blocked for some reason.  (The RtpsRelay can be used to overcome issues with multicast.)  Adding an RTPS TCP transport and allowing clients to connect to the RtpsRelay via TCP addresses these problems.  However, the combined scope of implementing RTPS TCP and the improvements to the RtpsRelay is most likely too much for OpenDDS 4.

The target environment above assumes that all of the participants are mutually reachable via a TCP connection.  Thus, a minimal replacement for the InfoRepo would allow a participant to connect to a well-known TCP-based service to get TCP locators for all of the other participants in the system.  With TCP locators in hand, the participant can connect to the other participants to complete discovery.  This design assumes an RTPS TCP transport so that RTPS discovery can be completed via the peer-to-peer TCP connection.  In this design, the centralized service is just a party-line for SPDP announcements over TCP.  

## Stuff we decided

* We will not assume that multicast works.
* We will assume that UDP works.
* We will work to add a TCP option but this may be deferred until resources are available.
  * TCP option may be delivered in the InfoRepo replacement or RtpsRelay 

## RtpsRelay for OpenDDS 4

### Discovery Performance

The performance dashboard currently contains three scenarios measuring RTPS discovery (disco), InfoRepo Discovery (disco-repo), and RTPS discovery where every message is routed through an RtpsRelay instance (disco-relay).  The disco-relay scenario fails for 120 participants.  The key question is how to improve the RtpsRelay to deliver discovery performance that is closer to the disco and disco-repo scenarios.

The RtpsRelay engages in discovery with participants for its own ends but does nothing to facilitate inter-participant discovery.  Instead, the RtpsRelay forwards the RTPS discovery messages so that participants can use the normal RTPS discovery protocol by just sending the messages to a different destination.  This causes the RtpsRelay to be a bottleneck in the discovery scenarios since the n^2 message traffic from the disco scenario must all flow through a single process.  The workers in the scenario are launched at the same time.  Staggering the start of the participants would help reduce the load.

The InfoRepo has a performance advantage since the n^2 discovery conversations are reduced to n discovery conversations with the InfoRepo.  Thus, the RtpsRelay must become more like the InfoRepo where each participant can use the RtpsRelay as a source of discovered entities instead of a message router.

### Proposed Design

Logically, we would like to support (local) RTPS Discovery and discovery through the RtpsRelay.  This suggests an architecture of composable discovery providers.  It is possible (and probable) that RTPS Discovery and the RtpsRelay Discovery will discover the same remote participant.  Each concrete discovery provider also needs access to the local entities so they can be advertised appropriately.

The RtpsRelay Discovery provider will use concepts from RTPS Discovery and is organized similarly.  Specifically, it will contain a write/reader for participants, publications, and subscriptions.  The RtpsRelay will have corresponding entities.  The entities can use either RTPS UDP, RTPS TCP, or both.

To achieve a performance gain, the RtpsRelay will only send samples that are relevant to the Participant.  That is, the RtpsRelay will have the responsibility of computing matches (or potential matches) and forwarding relevant samples to connected participants.  The writers on the RtpsRelay will resemble the existing volatile writer.  (Publisher-side) content-filtering may be an effective way to do this.

A previous iteration of the RtpsRelay projected all discovered writers and readers into the relay domain, i.e., every relay instance had all of the discovery information and could therefore perform matching.  The current implementation avoids this by learning the partitions in the domain and forwarding messages based on the partitions.  The existing approach is much more conservative with respect to memory while sacrificing some precision in message routing.

A request-reply protocol could be used to generate and maintain matches.  That is, an instance that discovers a new writer or reader (or QoS update) would disseminate it to the other relay instances which would then reply with matching readers or writers.  The matching readers or writers would then be written by the RtpsRelay to the participant.  The match should be recorded in both relay instances for routing purposes.  The participant message would need to be sent and received before the reader or writer.  Alternatively, the RtpsRelay discovery service could resolve the race condition on its end.  The request-reply protocol would need to accommodate RtpsRelay instances joining and leaving the cluster.

### Potential Issues

The RtpsRelay can offer both secure and open endpoints.

SPDP messages are used as a keepalive.  RtpsRelay discovery will need a mechanism to detect participants that are no longer alive so that the RtpsRelay can dispose and unregister entities that are no longer alive.  The underlying motivation behind this idea is to only forward SPDP through the RtpsRelay when necessary.

Participants using DDS security use the stateless and volatile endpoints of SEDP for authentication and key exchange.  The implication is that the RtpsRelay must still forward SEDP between participants.  However, this needs to be restricted to the stateless and volatile endpoints to achieve a performance benefit.

The addition of XTypes adds a potential step to the matching algorithm.  The RtpsRelay can either 1) take this into account by acquiring types from participants or 2) ignore it and let the participant deal with it.  Option (2) is similar to the preceding stateless/volatile in that the RtpsRelay would still need to forward type lookup messages between participants.

### Implementation Plan

This implementation plan assumes that the discovery interfaces and transport interfaces will be refactored as necessary.

1. Implement an in-memory discovery service.
2. Implement a compound discovery service.
3. Perform the following experiment.
   1. Create participant P1 that is using in-memory discovery A.
   2. Create participant P2 that is using in-memory discovery A and B.
   3. Create participant P3 that is using in-memory discovery B.
   4. P1 should discover P2.
   5. P2 should discover P1 and P3.
   6. P3 should discover P2.
4. Perform the following experiment.
   1. Create participant P1 that is only using in-memory discovery.
   2. Create participant P2 that is using in-memory discovery and RTPS Discovery.
   3. Create participant P3 that is using in-memory discovery and RTPS Discovery.
   4. Create participant P4 that is only using RTPS Discovery.
   5. P1 should discover P2 and P3.
   6. P2 should discover P1, P3, and P4.
   7. P3 should discover P1, P2, and P4.
   8. P4 should discover P2 and P3.
5. Copy the existing RTPS Discovery service to create an RtpsRelay Discovery Client implementation.
   1. The “writers” will only write to the RtpsRelay.
   2. The “readers” will only read from the RtpsRelay.
   3. The only exception to the preceding rules are the stateless and volatile endpoints.
   4. Logic needs to be updated to accommodate the application participant as a third-party.
6. Copy the existing RTPS Discovery service to create an RtpsRelay Discovery Server implementation.
   1. The “writers” need content-filtering so that samples are directed at specific clients.
7. Use the RtpsRelay Discovery Server implementation in the RtpsRelay and adjust message processing logic.
   1. The vertical SPDP port should only be for messages between clients and the application participant.  Client to client messages are no longer allowed.  The horizontal SPDP port no longer exists.
   2. The vertical SEDP port should only be for messages between clients and the application participant except for stateless and volatile messages which can be forwarded horizontally.
8. Add the request-reply protocol for matching.
9. Perform the following experiment.
   1. Create participant P1 that is only using RTPS Discovery.
   2. Create participant P2 that is using RTPS Discovery and RtpsRelay Discovery.
   3. Create participant P3 that is using RTPS Discovery and RtpsRelay Discovery.
   4. Create participant P4 that is only using RtpsRelay Discovery.
   5. P1 should discover P2 and P3.
   6. P2 should discover P1, P3, and P4.
   7. P3 should discover P1, P2, and P4.
   8. P4 should discover P2 and P3.

## TCP-based SPDP Repeater (TSR) for OpenDDS 4

### Proposed Design

The TSR attempts to provide multicast SPDP over TCP.  Each client connects to the TSR and sends SPDP over TCP.  When an SPDP message is received by the TSR, it forwards it to all of the other connected clients.

### Implementation Plan

1. Implement RTPS TCP.
2. Use RTPS TCP for data transport.
3. Use RTPS TCP for both SEDP and data transport.
4. Implement the TSR.
5. Extend RtpsDiscovery so that SPDP messages can be sent to and received from the TSR.

Improvements to discovery and transport subsystems can be improved before or after TSR Discovery.

### Design

Add a flag to the RtpsRelay that causes SPDP to be forwarded unconditionally (TSR-mode).
This flag applies to both the vertical and horizontal SPDP ports.

The client needs to use existing configuration (rtps relay spdp, spdpsendaddrs) or new configuration.

A special concern is the bench scenario where we need to prevent SPDP multicast among the workers.

Add to RtpsRelay Smoke tests to use this feature.

Limit existing bench scenario to a reasonable number of participants.

Create new bench scenario based on new feature.

Expected result is that performance is comparable to existing rtps-discovery scenario.
