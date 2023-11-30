Several users are integrating OpenDDS with Eprosima FastDDS and a significant number are using ROS2.
The purpose of this document is to collect and distill various issues, discussions, etc. so that users can be successful with OpenDDS and FastDDS.

# Discussions

* https://github.com/OpenDDS/OpenDDS/discussions/3974
  A user attempted to establish communication between OpenDDS and Eprosima FastDDS (ROS2).
  The user observed that setting the representation to `DDS::XCDR_DATA_REPRESENTATION` in the DataWriterQos was necessary.

# Issues

* https://github.com/OpenDDS/OpenDDS/issues/1883
  OpenDDS applications must use RtpsDiscovery and the rtps_udp transport for interoperability with FastDDS.

* https://github.com/OpenDDS/OpenDDS/issues/4245
  Issue related to fragmentation.

* https://github.com/OpenDDS/OpenDDS/issues/4268
  Issue with FastDDS.  Use XCDRv1 or XCDR.

* https://github.com/OpenDDS/OpenDDS/issues/4315
  Publisher and subscriber disagreed on the key for the topic.