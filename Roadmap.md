# On the Roadmap
  
* OpenDDS 4.0
  * https://github.com/orgs/OpenDDS/projects/12
  * C++ version and compiler upgrade
    * C++17 will be the language version
    * Compilers
      * g++ 11
      * clang 17 and defaults shipped with MacOS
      * Visual Studio 2022
  * Update GoogleTest submodule past 1.8 once C++03 support is dropped.
  * Make code generation default to `opendds_idl` for C++ user types to help transition away from `tao_idl`.
  * Remove currently deprecated elements:
    * `DDS_*VERSION` macros
    * Deprecated CMake options and behavior like passing C/C++ to `opendds_target_sources`.
    * `DomainRepoKey`, `RepositoryKey`, `SpdpRtpsRelayBeaconPeriod`, and `passive_connect_duration` config options, maybe responsive mode?
    * [`SpdpRequestRandomPort`](https://opendds.readthedocs.io/en/master/devguide/run_time_configuration.html#cfg-prop-rtps_discovery-SpdpRequestRandomPort)
    * [Decide on what RTPS port overflow does](https://github.com/OpenDDS/OpenDDS/blob/ba3dd97f1c6b1226190b54bf76ecc854725312e1/dds/DCPS/RTPS/MessageUtils.cpp#L150-L155)
    * `#pragma DCPS_DATA_TYPE`, `#pragma DCPS_DATA_KEY`, and `--no-dcps-data-type-warnings`
  * Remove support for CMake 3.3
  * [Better Release Tagging and Branching](https://github.com/OpenDDS/OpenDDS/issues/4761)
  * Rename classes using `ACE_Case` to `CamelCase`
  * Replace macros in user API like `TheParticipantFactory*` and `*_QOS_DEFAULT`
  * [64-bit `Time_t`](https://github.com/OpenDDS/OpenDDS/pull/4425)
  * should we keep the modeling SDK tests?
* OpenDDS 4.x
  * Build
    * Remove support in CMake for [using an IDL file with multiple targets](https://github.com/OpenDDS/OpenDDS/issues/4306#issuecomment-1968338609)
    * Resolve remaining CMake issues
      * Long-term solution for ACE
      * Java builds
      * Safety-profile builds
  * Documentation
    * Decide on consistent way of referring to transports and transport types in the documentation
  * IDL and Dynamic Types
    * Move idl2jni to opendds_idl
    * Replace `tao_idl` with `opendds_idl`
    * Finish XTypes/DynamicData
  * Discovery and Transport
    * Transport framework refactoring
      * RTPS UDP
      * RTPS TCP
      * Shared Memory
      * In Memory
    * Make RtpsRelay a viable replacement for the InfoRepo
    * Provide equivalent support for InfoRepo+TCP using the RtpsRelay and an RTPS+TCP transport
  * Observability
    * Convert to internal DDS topics
      * ParticipantLocationTopic
      * ConnectionRecord
      * ThreadStatus
      * All statistics collection and distribution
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
* [`map` support](https://github.com/OpenDDS/OpenDDS/pull/3603)
* Treat not using security like a special case of security, i.e., no-op security plugins
* RTPS 2.5

