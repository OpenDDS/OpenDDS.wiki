# On the Roadmap
  
* OpenDDS 4.0
  * Remove UDP transport
  * Remove multicast transport
  * Remove monitor and statistics support
  * Remove Excel plugin
  * Remove JMS support
  * Remove modeling SDK
  * C++ version and compiler upgrade
    * C++17 will be the language version
    * Compilers
      * g++ 11
      * clang 17 and defaults shipped with MacOS
      * Visual Studio 2022
  * Update GoogleTest submodule past 1.8 once C++03 support is dropped.
  * Make RTPS default transport
  * Make RTPS default discovery
  * Make code generation default to `opendds_idl` for C++ user types to help transition away from `tao_idl`.
  * Remove currently deprecated elements:
    * `DDS_*VERSION` macros
    * Deprecated CMake options and behavior like passing C/C++ to `opendds_target_sources`.
    * `DomainRepoKey`, `RepositoryKey`, `SpdpRtpsRelayBeaconPeriod`, and `passive_connect_duration` config options, maybe responsive mode?
    * [`SpdpRequestRandomPort`](https://opendds.readthedocs.io/en/master/devguide/run_time_configuration.html#cfg-prop-rtps_discovery-SpdpRequestRandomPort)
    * [Decide on what RTPS port overflow does](https://github.com/OpenDDS/OpenDDS/blob/ba3dd97f1c6b1226190b54bf76ecc854725312e1/dds/DCPS/RTPS/MessageUtils.cpp#L150-L155)
    * `#pragma DCPS_DATA_TYPE`, `#pragma DCPS_DATA_KEY`, and `--no-dcps-data-type-warnings`
  * Remove support for CMake 3.3
  * Release branching and tagging:
    * Change release tagging from `DDS-X.Y[.Z]` to `vX.Y.Z`
    * Add stable major and minor release branches: `vX` and `vX.Y`
    * Change minor release development branches from `DDS-X.Y-branch` to `vX.Y-dev`
    * Add a branch for possible future OpenDDS 3.X development called `v3-dev`
      * OpenDDS 4.X would get a `v4-dev` after master switches to OpenDDS 5
    * Example workflow for a release of OpenDDS 3.30.0:
      * Create release commit on `v3-dev` branch
      * Create `v3.30.0` tag
      * Update `v3` branch to point to `v3.30.0`
      * Create `v3.30` branch to point to `v3.30.0`
      * Create post release commit on `v3-dev` branch
      * Create `v3.30-dev` branch to point to `HEAD`
    * Example workflow for a release of OpenDDS 3.30.1:
      * Create release commit on `v3.30-dev` branch
      * Create `v3.30.1` tag
      * Update `v3` branch to point to `v3.30.1` (if there wasn't a 3.31 release yet)
      * Update `v3.30` branch to point to `v3.30.1`
      * Create post release commit on `v3.30-dev` branch
      * Update `v3.30-dev` to point to `HEAD`
    * OpenDDS 4.X (or what ever the latest major version is) would use `master` instead of `vX-dev`.
  * Rename classes using `ACE_Case` to `CamelCase`
  * Replace macros in user API like `TheParticipantFactory*` and `*_QOS_DEFAULT`
  * [64-bit `Time_t`](https://github.com/OpenDDS/OpenDDS/pull/4425)
* OpenDDS 4.x
  * Remove support in CMake for [using an IDL file with multiple targets](https://github.com/OpenDDS/OpenDDS/issues/4306#issuecomment-1968338609)
  * Decide on consistent way of referring to transports and transport types in the documentation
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
  * Replace internal statistics with Internal DDS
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

