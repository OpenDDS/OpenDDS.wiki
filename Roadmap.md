# On the Roadmap

* OpenDDS 3
  * [Finish ConfigStore work](https://github.com/orgs/OpenDDS/projects/2)
  * 3 to 4 Transition
    * Remove UDP transport
    * Remove multicast transport
    * Remove monitor
    * Remove internal statistics
    * Remove Excel plugin
    * Remove JMS support
    * Remove modeling SDK
    * C++ version and compiler upgrade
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
    * Rename classes using ACE_Case to CamelCase
    * Replace macros in user API like `TheParticipantFactory*` and `*_QOS_DEFAULT`
* OpenDDS 4
  * Remove dependency on TAO
    * Replace `tao_idl` with `opendds_idl`
    * Make RtpsRelay a viable replacement for the InfoRepo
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
  * Provide equivalent support for InfoRepo+TCP using the RtpsRelay and an RTPS+TCP transport 
  * Move idl2jni to opendds_idl
  * 4 to 5 Transition
    * Remove InfoRepo
    * Remove TCP transport
    * Remove ITL
    * Remove Wireshark dissector
    * Repository restructuring
* OpenDDS 5
  * Discovery refactoring
  * 5 to 6 transition
    * Move static discovery to another repository
    * Move FACE 2.x to another repository 

# Not on the Roadmap (yet)

* Replace Qos_XML_Handler with a standard's based approach like DDS-XML or DDS-JSON