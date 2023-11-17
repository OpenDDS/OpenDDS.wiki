# Design Principles

An implementation, like OpenDDS, is a series of decisions.  If the same decisions are made in the same or a similar way, then the implementation will have a coherent design.  Design is important because it leads to consistency when working with the implementation which in turn leads to efficiency as one is able to see patterns and predict behavior.  Said another way, design reduces the amount of effort required to understand an implementation.

Design begins with a set of requirements.  There are two kinds of requirements:  functional and non-functional.  Functional requirements describe what the implementation must do.  Non-functional requirements describe how the implementation may be organized.  Given a functional requirement, the non-functional requirements allow one to evaluate different designs to find an optimal or preferred one.  Non-functional requirements must be consistently interpreted to yield a coherent design.

The goal of this document is to describe both the functional and non-functional requirements of OpenDDS.  Most of the functional requirements of OpenDDS are straightforward as they are defined by various specifications and standards.  Furthermore, many of them can (or could with a different design) be tested.  The non-functional requirements represent the values of the OpenDDS developers and are the easiest to compromise.  Each OpenDDS developer has the responsibility of knowing the non-functional requirements, knowing how to apply them to their individual work, and enforcing them through the review process.

# Functional Requirements

* Compliance with the OMG DDS Spec
* Compliance with the OMG RTPS Spec
* Compliance with the OMG DDS Security Spec
* Compliance with the OMG XTypes Spec
* Compliance with the STUN/ICE RFCs
* IDL to C++ Mapping (eventually C++11)
* Java Mapping (eventually externalize implementation)
* Compliance with FACE TS 2.x (eventually externalize implementation)

## Use cases and compatibility with external systems

* XRCE
* ROS2
* Language bindings
  * Node.js
  * Python
  * OpenDDS#

# Non-Functional Requirements

1. Maintainability
   1. Fix issues before they show up on scoreboard
2. Testability
   1. Testing at multiple levels
   2. Ability to test subsystems in isolation
   3. Code coverage
3. Ease of Use (developers using OpenDDS)
4. Monitorability, Diagnostics
   1. Support for monitoring tools
   2. Ways to help analyze problems
   3. Debug levels and log categories/tags
   4. Error reporting, more than just a return code (see OpenSSL)
   5. Remotely set debug levels, etc.
   6. Get log files remotely or redirecting log output
5. Efficiency and Scalability
6. Portability
