# On the Roadmap

* OpenDDS 3.28
  * Finish at least some subset of [planned CMake improvements](https://github.com/OpenDDS/OpenDDS/pull/4374)
  * [XCDR2 ValueWriter](https://github.com/OpenDDS/OpenDDS/pull/4421/files)
  * DevGuide Config work
  * [Finish ConfigStore work](https://github.com/orgs/OpenDDS/projects/2)
  * Tentatively scheduled for 2024-04-12
* OpenDDS 3.29
  * [`create_sample` and `create_dynamic_sample`](https://github.com/OpenDDS/OpenDDS/pull/4373)
  * User can receive a dynamic data sample, modify it, and send it
  * [`@optional` support](https://github.com/OpenDDS/OpenDDS/pull/4364)
  * [`map` support](https://github.com/OpenDDS/OpenDDS/pull/3603)
  
* OpenDDS 4.0
  * Remove UDP transport
  * Remove multicast transport
  * Remove monitor
  * Remove internal statistics
  * Remove Excel plugin
  * Remove JMS support
  * Remove modeling SDK
  * C++ version and compiler upgrade
  * Update GoogleTest submodule past 1.8 once C++03 support is dropped.
  * Make RTPS default transport
  * Make RTPS default discovery
  * Remove currently deprecated elements:
    * `DDS_*VERSION` macros
    * Deprecated CMake options and behavior like passing C/C++ to `opendds_target_sources`.
    * `DomainRepoKey`, `RepositoryKey`, `SpdpRtpsRelayBeaconPeriod`, and `passive_connect_duration` config options
    * `#pragma DCPS_DATA_TYPE`, `#pragma DCPS_DATA_KEY`, and `--no-dcps-data-type-warnings`
  * Remove support for CMake 3.3
  * Release branching and tagging:
    * Change release tagging from `DDS-X.Y[.Z]` to `vX.Y.Z`
    * Add stable major and minor release branches: `vX` and `vX.Y`
  * Rename classes using `ACE_Case` to `CamelCase`
  * Replace macros in user API like `TheParticipantFactory*` and `*_QOS_DEFAULT`
  * [64-bit `Time_t`](https://github.com/OpenDDS/OpenDDS/pull/4425)
  * Remove support in CMake for [using an IDL file with multiple targets](https://github.com/OpenDDS/OpenDDS/issues/4306#issuecomment-1968338609)
  * Decide on consistent way of referring to transports and transport types in the documentation
* OpenDDS 4.x
  * Remove dependency on TAO
    * Replace `tao_idl` with `opendds_idl`
    * Make RtpsRelay a viable replacement for the InfoRepo
    * Provide equivalent support for InfoRepo+TCP using the RtpsRelay and an RTPS+TCP transport
  * Resolve remaining CMake issues
    * Long-term solution for ACE
    * Java builds
    * Safety-profile builds
  * Finish XTypes/DynamicData
  * Transport framework refactoring
    * RTPS UDP
    * RTPS TCP
    * Shared Memory
    * In Memory
  * Move idl2jni to opendds_idl
  * Convert ParticipantLocationTopic and ConnectionRecord to internal DDS topics
* OpenDDS 5.0
  * Remove InfoRepo
  * Remove TCP transport
  * Remove ITL
  * Remove Wireshark dissector
  * Repository restructuring
* OpenDDS 5.x
  * Discovery refactoring
* OpenDDS 6.0
  * Move static discovery to another repository
  * Move FACE 2.x to another repository

# Not on the Roadmap (yet)

* Replace Qos_XML_Handler with a standard's based approach like DDS-XML or DDS-JSON
