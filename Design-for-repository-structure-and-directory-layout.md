# Introduction

The purpose of this document is to capture proposals for changes in repository structure and directory layout for OpenDDS.
Many of these proposals can be considered breaking changes so a major version is the ideal time to implement them.
Changes in repository structure refer to eliminating programs and libraries by merging with something else or moving them to an external repository.
Changes in directory layout refer to moving files and directories to solve certain problems related to compiling with OpenDDS and for consistency.

# Repository Structure

Moving functionality to external repositories
* Creates a degree of independence between the repositories
* Reduces the amount of code in the main repository
  * Reduces the amount of time spent building and testing
* Forces us to design APIs and interfaces in a way that promotes reuse
* Allows us to **track** which features are being used via downloads, GitHub traffic, mailing list traffic, etc..
* Allows features to move into obsolescence without disturbing the OpenDDS repository.

It is impossible to define an objective criteria for what should or should not be in the main repository.  However, the following list contains some items to consider:
1. User experience - Would it be frustrating for most users to not have this feature in the main repository?
2. Maintainability - Would it be easier or more difficult to maintain a feature in an external repository?  Would it be easier or more difficult to maintain the main repository?  This analysis could consider things like code size, build time, testing time, etc.
3. Coupling - Does the feature depend on support from core libraries?  For example, currently the RtpsRelay requires support in Rtps Discovery and the Rtps Transport.  If this were factored out, then the RtpsRelay and its support would be a candidate for an external feature.

## Future of opendds_idl

### Monolith vs. Plugin Architecture

Opendds_idl is a monolithic program that parses IDL and produces a variety of artifacts.  In compiler terminology, it is composed of a front-end which parses the IDL and a number of back-ends that convert the IDL into the desired artifact.  Some back-ends depend on one another.  Static builds of opendds_idl are useful, especially for cross-compiles.  In this case, one doesn't have to keep track of LD_LIBRARY_PATH, etc. for the host tools.

Converting opendds_idl to a plugin architecture would result in a common front-end driver program that parses the IDL and a number of loadable back-ends that would then process the IDL and produce the desired output.  Using a plugin architecture creates the opportunity to move functionality out of the repository housing opendds_idl, e.g., FACE, which reduces the scope of changes.

If the loadable modules are unattainable, then the relevant parts of opendds_idl should be factored out into a framework or toolkit for constructing IDL compilers.  The main repository would use the toolkit to produce a compiler for C++.  A repository for Java support could use the toolkit to produce a compiler for Java.  A program that uses the toolkit would be a driver.

**Decision:**  We will go with the plugin architecture for now.  Putting functionality into separate libraries also enables drivers to be built later that use those libraries.

### Main Repository vs. Separate Repository

Currently opendds_idl lives in the main repository.  When cross-compiling for safety builds, the host version of opendds_idl is built while a target version is not.  Conceptually, the monolith vs. plugin architecture is independent of the main repository vs. separate repository.  Practically, they should be considered together.

Moving opendds_idl (program or library/toolkit) to a separate repository has a number of ramifications.
1. It (or one of its derivatives, see previous section) becomes a dependency for the user.
2. It (or one of its derivatives, see previous section) becomes a dependency for OpenDDS.
3. It clarifies the relationship between the idl compiler and OpenDDS.  Does the IDL compiler use concepts which are not relevant to the majority of usages, e.g., XCDR serialization?  Currently, opendds_idl has a common dependency with the middleware.  This common dependency would need to be factored out.
4. It reduces the amount of code in the OpenDDS repository.
5. It allows OpenDDS to pick stable releases of opendds_idl.

**Decision:** opendds_idl will stay in the main repository.
The cost of moving it out outweighs the cost of keeping it in.

## Fold idl2jni into opendds_idl

Idl2jni lives at java/idl2jni.  Maintaining idl2jni apart from opendds_idl precludes opportunities for improvements in one to be shared by the other.  Folding idl2jni into opendds_idl has one of two interpretations depending on the choices made for opendds_idl.
1. All of the idl2jni code is folded into opendds_idl.
2. Idl2jni is implemented as a plugin or driver for opendds_idl.

**Decision:** Rewrite idl2jni as a plugin for opendds_idl.

## Should the Java bindings be in a separate repo?

Moving the Java bindings to a separate repository would
1. Reduce the amount of code in the main repository.
2. Make Java support dependent on C++ support.
3. Make “Java” releases dependent on “C++” releases, i.e., Java support could use older C++ support and upgrade when necessary.  The value of this is debatable but could be used to advantage.  For example, a feature could be introduced in C++ and vetted before being exposed in Java.
4. Require existing CI to be refactored into a new repository.  CI on the new repository will need to be monitored.  This change may extend to the build farm as well.
5. Possibly improve the Java experience to be more modern.  Ideally, OpenDDS would be packaged in such a way that is appetizing for modern Java developers.
6. Require independent documentation for Java support.
7. Allow us to track how many people are using it by forks, github stars, downloads, etc.

IDL support can be achieved in a number of ways.  However, the most pleasing arrangement is for the IDL support to be entirely in the Java repository.  This means that either
1. Idl2jni lives (as is) in the new repository.
2. Idl2jni is implemented as a plugin or driver for opendds_idl.

**Decision:**  Move the Java bindings and support to a separate repository.
While not as easy as nodejs, moving Java support to a separate repository would set a standard expectation for subsequent language bindings.

## Move Modeling SDK to independent repo

The Modeling SDK is an Eclipse Plugin that allows a developer to define an application with UML and generate code.  Moving the Modeling SDK to a separate repository would
1. Reduce the amount of code in the OpenDDS repository including tests.
2. Allow the Modeling SDK to be released independently of OpenDDS and vice versa.
3. Allow the Modeling SDK to slip into obsolescence without affecting OpenDDS.
4. Require independent documentation for the Modeling SDK.
5. Allow us to track how many people are using it by forks, github stars, downloads, etc.

**Decision:**  Remove the modeling SDK at a major release.
There has been no interest in the modeling SDK since at least 2013.

## Move Bench to independent repo

Conceptually, the Bench performance test framework is just an application that uses OpenDDS and therefore could easily be migrated to a separate repository.  Doing so would:
1. Require CI to be set up and monitored for the new repository.
2. Allow Bench to be pinned to released versions.
3. Require independent documentation for Bench (which is already done).
4. Allow us to track how many people are using it by forks, github stars, downloads, etc.

There is concern that Bench::Builder should stay in the OpenDDS repository for DDS-JSON or DDS-XML support.  The current proposal would move this support to the new repository and copy it back in as a starting point when DDS-JSON/DDS-XML support is implemented.

**Decision:** Move Bench to an independent repository.

## Move Wireshark dissector to independent repository

The Wireshark dissector is a plugin for Wireshark that allows samples to be dissected.  It depends on ITL (which is deprecated and should be replaced with DDS-JSON, DDS-XML, or something else defined by a spec).  Moving the Wireshark dissector to an independent repository would:
1. Reduce the amount of the code in the main repository.
2. Allow the dissector to be pinned to released versions.
3. Require CI to be set up for the new repository.
4. Allow us to track how many people are using it by forks, github stars, downloads, etc.

The library for ITL could be moved with the dissector.  The ITL dependency in opendds_idl can be dealt with in three ways:
1. Do nothing (if the approach for opendds_idl) allows it.
2. Move ITL with the dissector.  This assumes that opendds_idl is using a plugin architecture or is a toolkit.  Thus, the user will need to run the idl compiler on the IDL to produce ITL (as opposed to generating it in the initial pass).
3. Dispose of it by updating the dissector to use XTypes and/or DDS-JSON or DDS-XML support. 

**Decision:** Wait and then remove.
The dissector was designed for a system using the TCP transport (and possibly the InfoRepo).
Both of these will eventually be removed from the repository.
At the point they are removed, the dissection should be removed as well.
Any effort spent on the dissector should be redirected to Wireshark's own RTPS dissector.

## Move Shapes Demo to independent repo

The Shapes Demo is similar to Bench in that it is just an application that uses OpenDDS.  Moving it to a separate repository would have the same advantages and disadvantages of moving Bench.

**Decision:** Move the shapes demo to an independent repository.

## Move Static Discovery to independent repo

Static Discovery was added as part of the Safety Profile and FACE initiatives. The sponsoring organization required a configuration-driven (instead of emergent) discovery topology.  It is not a formal requirement of FACE.  We occasionally get GitHub issues and mailing lists posts about Static Discovery.  Moving Static Discovery to a separate repository:
1. Allow us to track how many people are using it by forks, github stars, downloads, etc.
2. Require independent documentation.
3. Provide us with a concrete example of an independent discovery implementation.  This would force us to improve the Discovery API to make this possible.  Also, certain functions in the RtpsTransport exist to serve Static Discovery.  Part of this effort would be making these things first-class citizens.
4. Reduce the amount of code in the main repository.

**Decision:** Eventually, move to an independent repository.
The discovery APIs and interfaces needs to be refactored so that static discovery can exist outside of the main repository.

## Move FACE to independent repo

Moving FACE support to an independent repository would conceptually be similar to providing Java support in an independent repository as the IDL compiler is involved.  Moving FACE to an independent repository would:

1. Reduce the amount of code in the main repository.
2. Make FACE support dependent on C++ support.
3. Make FACE releases dependent on “C++” releases
4. Require new CI to be set up, monitored, etc.
5. Require independent documentation for FACE support.
6. Create an expectation for how FACE3 could be supported, either in the new repository or in another.
7. Allow us to track how many people are using it by forks, github stars, downloads, etc.
8. Allow FACE to fade into obsolescence without disturbing the main repository.

**Decision:** Move to independent repository when possible.

## Don't Move RtpsRelay to independent repo

As an application, the RtpsRelay could be moved to an independent repository in the same way that Bench or the Shapes Demo could.  However, various parts of RTPS Discovery and the RTPS Transport have special handling for the RtpsRelay.  Thus, it has aspects of Static Discovery.  If the support for the RtpsRelay was genericized, then moving it to an independent repository is possible.  However, this only becomes possible if it could be factored out into a plugin.  Then, the plugin that uses the RtpsRelay and the RtpsRelay application could be moved into an independent repository and versioned together.  Achieving this object would require considerable design and implementation work and is not recommended at this time.

**Decision:** Keep the RtpsRelay in the main repository.

## ExcelRTD and Monitor

No one is (or should be) using these.

**Decision:** Remove.

## JMS Support

No one is (or should be) using this.

**Decision:** Remove.

## Inspect

The intent of the inspect tool is to serve as a debugging aide.  Consequently, it makes sense to leave it in the OpenDDS repository.

**Decision:** Keep inspect in the main repository.
 
## Summary of Repository Refactoring Proposals

### Remove

#### Discovery

* DCPSInfoRepo (including the server, its discovery lib, supporting tools, etc.)

#### Transports

* udp
* multicast

#### Add-ons

* JMS, ExcelRTD, Monitor (both the Qt app and the library), Wireshark dissector (including ITL?)

### Move to External Repository

* Java
* Modeling SDK
* Bench
* Shapes Demo
* Static Discovery and FACE Transport Services (single repository but each can be used independently)  ->  name? opendds-face

# Directory Layout

Moving files around creates a problem with respect to pulling in changes from 3.x.  Thus, these changes should probably be delayed to avoid these complications.

The proposal is to:
1. Factor each library and tool (or tool suite) in a top-level directory.
2. The directory structure is
   * OpenDDS/Dir/
     * include/OpenDDS/*.h
     * src/*.h *.cpp
     * docs
     * unit-tests
     * integration-tests
     * stress-tests
     * micro-benchmarks
     * ...
3. Compiled libraries will still be placed in $DDS_ROOT/lib
4. Compiled binaries will still be placed in $DDS_ROOT/bin
The install process will copy headers from the include directories, e.g., DdsSecurityLib/include/OpenDDS/Foo.h -> /usr/local/include/OpenDDS/Foo.h.
   * This implies that the different libraries should have uniquely named public headers.  If possible, CMake will check this constraint.  Otherwise, the lint script will be extended with this functionality.
6. Libraries, tools, plugins, etc. should be renamed for consistency.
   * Transports should end in TransportLib.
   * Discoveries should end in DiscoveryLib.
   * Libraries should end in Lib.
7. Rename files for consistency
   * TODO:  Determine the proper use of CamelCase, ACE_Case, snake_case, etc.
8. This structure makes it possible to add and remove modules.

Here is a proposed list of top-level directories.  Some of these might not exist after actions from the first section are accomplished.

* RtpsRelay
  * RtpsRelayLib (tools/dds/rtpsrelaylib)
  * RtpsRelay (tools/rtpsrelay)
* Inspect (tools/inspect)
* Deps
  * rapidjson (tools/rapidjson)
* scripts (tools/scripts)
* performance-tests (performance-tests)
* OpenDDSIdl (dds/idl)
* RtpsUdpTransportLib (dds/DCPS/rtps_udp)
* TcpTransportLib (dds/DCPS/transport/tcp)
* ShmemTransportLib (dds/DCPS/transport/shmem)
* DdsSecurityLib (dds/DCPS/security)
* RtpsLib (dds/DCPS/RTPS [core library])
* RtpsDiscoveryLib (dds/DCPS/RTPS [discovery])
* IceLib (dds/DCPS/RTPS/ICE) ?
* QosXmlLib (dds/DCPS/QOS_XML_Handler)
* UtilLib (dds/DCPS [OpenDDS_Util.mpc]) - always static build
* DcpsLib 
* Examples
  * Removed: Ishapes (examples/DCPS/ishapes)
  * DistributedContent (examples/DCPS/DistributedContent)
  * Removed: MessengerImr (examples/DCPS/Messenger_Imr)
  * Removed: MessengerIogrImr (examples/DCPS/Messenger_IOGR_Imr)
  * StockQuoter (examples/DCPS/IntroductionToOpenDDS)
  * Messenger (DevGuideExamples/DCPS/Messenger)
  * MinimalMessenger (DevGuideExamples/DCPS/Messenger.minimal)
  * ZeroCopyMessenger (DevGuideExamples/DCPS/Messenger_ZeroCopy)
  * Removed: FaceMessenger (DevGuideExmaples/FACE/Simple)

Top-level CMakeLists.txt builds
* libOpenDDS.so - potentially shared library containing code from:
  * DcpsLib
  * RtpsUdpTransportLib
  * DdsSecurityLib
  * RtpsLib
  * RtpsDiscoveryLib
  * IceLib
  * QosXmlLib
  * UtilLib

Namespaces: a static library can have multiple namespaces but each (leaf) namespace belongs to a single library
* DDS
  * XTypes
* OpenDDS
  * Util
  * DCPS
  * Transport
  * Discovery
  * RTPS

The following are moved or removed:
* IntermediateTypeLang(Lib) (tools/IntermediateTypeLang)
* InfoRepoDump (tools/dcpsinfo_dump) could also be packed with InfoRepo
* WiresharkDissector (tools/dissector)
* ExcelRTD (tools/excelRTD)
* Modeling (tools/modeling)
* Monitor (tools/monitor)
* MonitorLib (dds/monitor)
* Repoctl (tools/repoctl)
* integration-tests/ (tests)
* stress-tests/ (tests/stress-tests)
* unit-tests/ (tests/unit-tests)
* Idl2jniRuntimeLib (java/idl2jni/runtime)
* Idl2jni (java/idl2jni/codegen)
* idl2jniCorbaLib (java/idl2jni/corba)
* DcpsJavaLib (/java/dds)
* TaoJavaLib (/java/tao)
* JmsLib (/java/jms)
* FaceLib (FACE, dds/FACE)
* MulticastTransportLib (dds/DCPS/transport/multicast)
* UdpTransportLib (dds/DCPS/transport/udp)
* InfoRepoDiscoveryLib (dds/DCPS/InfoRepoDiscovery)
* CorbaLib (dds/CORBA/tao)
* InfoRepo (dds/InfoRepo)

The cmake and etc directories will be left alone unless there is a good reason to modify them.  The docs directory should be tidied up and distributed among the modules (this may not be feasible based on the limitation of Sphinx).  A top-level docs directory should still exist for general guidelines, procedures, etc.

## From Fred

Here are some of my thoughts:

* Put all of the source for the core libraries and programs into one directory and organize it by those libraries and programs. This means breaking up DDS_ROOT/dds. The current structure puts almost everything somewhere in dds/DCPS even if it’s not part of the DCPS library. This might or might not include the Java part of OpenDDS if we’re not moving it to its own repo.
* This is somewhat separate from the previous point, but very related: I’d like includes to be more logical. Although it’s unlikely, this would help avoid something like the the VERSION file conflicting with #include <version>  again. Another reason is[ avoiding using “dds” as the base include directory.](https://github.com/objectcomputing/OpenDDS/discussions/2160) I’m not sure what that would necessarily look like though. Part of this will probably come free with organizing the headers by the libraries they go with. We could include the whole core source directory, the individual library directories, or we could include a subdirectory inside the library directory.
  * The “most proper” solution to the VERSION/#include <version> issue would be separate include directories that other projects have. It would also help with another issue I think OpenDDS has, which is that it exposes basically all of its innards in its headers. A separate include directory would also probably be annoying to deal with.
* This might be a bit off topic, but something that has bugged me for a while is the consistency of library names. In OpenDDS_FACE and libOpenDDS_QOS_XML_XSC_Handler acronyms are capitalized, while they aren’t in all the other library names. After OpenDDS_ camel case with no underscore is used except in OpenDDS_QOS_XML_XSC_Handler and OpenDDS_Rtps_Udp. I don’t really have a strong opinion on what they should be, but they should probably be consistent. One suggestion I do have is for the discovery libraries to be suffixed with “Discovery” (InfoRepo already is, though I guess that’s to help distinguish itself from the other InfoRepo libraries) and transport libraries to be suffixed with “Transport”.
* If they’re going to live in the repo, put all third party dependencies in a single top-level directory. This has similar rationale as the core source directory and that’s declaring everything upfront.
* Merge DevGuideExamples and examples and maybe see if we can remove some of that content if it’s not relevant anymore in v4.
* This is one possible example:
  * src or source (Here I was thinking that this directory is what’s passed to -I, but as I mentioned before this could work differently and we could drop the OpenDDS_ prefix)
    * OpenDDS_Dcps
    * OpenDDS_RtpsDiscovery
    * OpenDDS_RtpsUdpTransport
    * OpenDDS_Face (If it’s staying)
    * opendds_idl
    * ...
  * deps or third-party
    * ACE_TAO
    * googletest
    * rapidjson
    * ...
  * examples
    * DCPS
      * Messenger
      * ...
    * ...
  * tests
    * integration-tests
    * unit-tests
    * stress-tests
    * performance-tests (if not in separate repository)

## From Adam
In general I agree with what @Fred Hornsey commented on.  There are probably some details to work out on how to do the main source code directory layout.

Also consider that we’d like to be able to merge code changes between v3 and v4.

## From Fred

If we use git mv it looks git can handle it to some extent according to this[ stack overflow answer](https://stackoverflow.com/a/35424721/9189546). I don’t know if the unit of the config value they mention is in just renames or commits in general though.

# Multi-repository Design

A possibility that has not been explored or analyzed is that of a multi-repository design.

In this design, there is a core repository consisting of
* common utilities
* InternalDataWriters and InternalDataReaders
* DCPS spec implementation (DW/DR/QoS)
* IDL backend
* Submodules:
  * ACE/ACE-like
  * IDL frontend

There would then be an integration repository consisting of
* Submodule: Core
* Scripts for getting other modules integrated (configure)
* Scripts for testing multiple repositories

There would then be additional repositories:
* RTPS repository
  * Includes DDS Security
* Java bindings repository
  * IDL backend

Open questions include
* How to handle common dependencies (for example, 2 different repos that need an XML parser, gtest)?
  * use something like Conan/vcpkg
  * Make these go through the Core repository
