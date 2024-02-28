# Goals and Assumptions

Goals, in no particular order
* Performance - throughput, latency
* Conformance - with RTPS and other specs (STUN/ICE)
* Maintainability - how easily can the code be tested
* Extensibility - what is the burden of adding a new "transport" to the framework?

Assumptions
* RTPS is fundamental to OpenDDS v4
* Users want (to varying degrees) support for UDP, TCP, Shared Memory as underlying communication mechanisms

# Transport's Role in OpenDDS

Common types/concepts from RTPS's "Structure Module"
* Writer, Reader, Participant, HistoryCache, CacheChange
* GUID, SequenceNumber, Locator, InstanceHandle, QoS (as metadata)

Not all users of the transport subsystem need to be DDS/DCPS, but when the user is DDS/DCPS
* DataWriters/DataReaders are bound to RTPS Writers/Readers
* Transport subsystem is made aware of QoS and implements policies that are tied to transport behavior (including management of HistoryCache)

# Separation of Concerns

DCPS or other User
* Provide configuration data to the transport
* Inform the transport of entity and association changes
* Create/consume CacheChanges

Protocol
* Transforms CacheChanges to/from RTPS Messages
* Is aware of transport's capabilities (multicastable? reliable?)

Transport
* Binding of RTPS Message to underlying medium (tcp, udp, shmem)
  * Responsible for generating Locators
* May change Messages after PE generates them (example: framing in TCP)

# Layer Diagram

<User>
<HistoryCache>
<Protocol>
<Transport> (1 Protocol to N Transports: Routing) : udp, tcp, relay, (testing)
<Socket>: interface is just in terms of address and bytes (POSIX sendmsg)

Multiple layers support different use cases (local, shmem)

Where do we handle…? Reliability; Fragmentation; Security

HistoryCache as its own interface that can be used by things that don't need a "real transport" (testing, local reader/writer association, maybe shmem)

User config - defaults, custom binding, tree of objects

# Potential Approaches / Next Steps

* Derive requirements for Internal DDS (msg routing)
  * Block diagram of end-to-end interactions for simple 1-to-1 with rtps_udp-like transport
  * Sequenced edges overlaid on the blocks (Internal DDS topics?) -> components/connectors
* Replace rtps_udp's transport send/recv strategies with Socket Services
* Develop the HistoryCache first, then use it for:
  * Just testing HC -> HC interaction
  * DW -> HC -> HC -> DR
  * Discovery Writer -> HC -> (test stand-in for RTPS)
  * (test stand-in for RTPS) -> HC -> Discovery Reader
* How does the design diagram change for: 
  * Multiple participants
  * Dynamic transports (via netlink or configuration or ?); multiple paths for a given DW/DR
  * Underlying transports are both reliable and unreliable (tcp, udp) - are Heartbeats sent to TCP?

# RTPS Consolidation

* Factor out RTPS primitives (data structures, algorithms) so they can be tested
* Use this library to construct an RTPS module that is both a transport and a discovery
  * Use Internal DDS to decouple

# In-Memory Transport

* Implement an In-Memory Transport
* All participants must be in the same process
* Primary use is testing but 1) it could be used in production and 2) it serves as a reference example for implementing a transport

# IPV6 Support

The support for IPV6 should be considered and redesigned if necessary.
One issue is that a build with IPV6 prefers IPV6 addresses.
A host may have IPV6 addresses but routes may be missing or there may be other misconfiguration that prevents the system from working.
Thus, at a minimum, OpenDDS should have a flag for enabling/disabling IPV6 at run-time.
Support for determining if IPV6 is broken would be a bonus.

Another angle to consider is configuration.
For example, if a user specifies an address, can that address be IPV4, IPV6, or both?
If both, then is it easy to understand for the user, and what challenges does it pose for the implementation?

