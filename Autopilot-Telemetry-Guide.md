The Datalink node has become an incredibly multifaceted node in the STARDOS system. This guide is to help those writing nodes to understand the autopilot telemetry subsystem, which publishes various information received from PX4 to ROS2 topics.

For more detail on building and running the Datalink node, as well as about its internals, see [the datalink readme](https://github.com/AggieAir/stardos_datalink/blob/master/README.md).

Throughout this document, "aircraft" will stand in as the aircraft name.

## `/aircraft/system_time`

* [MAVLink message](https://mavlink.io/en/messages/common.html#SYSTEM_TIME)
* [STARDOS interface](https://github.com/AggieAir/stardos_interfaces/blob/master/msg/SystemTime.msg)

This topic publishes time since boot and UNIX time.

Notice that these numbers are in different units.

## `/aircraft/attitude`

* [MAVLink message](https://mavlink.io/en/messages/common.html#ATTITUDE)
* [STARDOS interface](https://github.com/AggieAir/stardos_interfaces/blob/master/msg/Attitude.msg)

This topic publishes roll, pitch, and yaw of the aircraft.

## `/aircraft/gps_raw`

* [MAVLink message](https://mavlink.io/en/messages/common.html#GPS_RAW_INT)
* [STARDOS interface](https://github.com/AggieAir/stardos_interfaces/blob/master/msg/GPSPosition.msg)

This topic publishes raw GPS output, including latitude, longitude, and altitude **in MSL**. It publishes even without a GPS lock.

This is also published on `/aircraft/gps_position` but this is deprecated.

## `/aircraft/global_position`

* [MAVLink message](https://mavlink.io/en/messages/common.html#GLOBAL_POSITION_INT)
* [STARDOS interface](https://github.com/AggieAir/stardos_interfaces/blob/master/msg/GlobalPosition.msg)

This topic publishes more refined GPS output, including altitude **in AGL**. This should suffice in most cases, but `/aircraft/gps_raw` has a lot more detail, in case you need it.