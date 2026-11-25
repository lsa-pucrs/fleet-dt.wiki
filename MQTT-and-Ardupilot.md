# MQTT and Ardupilot

Both links are the repository's own code, with no external library.

## MQTT 5.0

`adapters/mqtt/fdt_mqtt_wire.c` encodes and frames the packets;
`fdt_mqtt.c` runs the connection over POSIX sockets: CONNECT, PUBLISH at
QoS 0 or 1 with PUBACK, SUBSCRIBE with wildcards, PINGREQ, DISCONNECT.
`tests/test_mqtt_wire.c` checks the packets byte for byte.

`make mqtt-test` starts a ground and a boat broker joined by the bridge rules
of [`config/mosquitto/`](https://github.com/lsa-pucrs/fleet-dt/blob/master/config/mosquitto) and checks that 133 raw
samples become 4 regulated messages on the ground, with no raw sample across.

| Topic | Direction |
|---|---|
| `fleet/<v>/raw/<sensor>` | autopilot to boat broker; stays on the boat |
| `fleet/<v>/lsdt/<sensor>` | boat to ground, one message per sensor per tick |
| `fleet/<v>/goal`, `fleet/<v>/act` | ground to boat |

## MAVLink (Figure 3)

`adapters/mavlink/fdt_mavlink_wire.c` frames MAVLink 1 and 2 and folds
SCALED_IMU2, GPS_RAW_INT, LOCAL_POSITION_NED, SCALED_PRESSURE and
BATTERY_STATUS into `Iᵗ`. `Aᵗ` leaves as RC_CHANNELS_OVERRIDE (Rover:
steering on channel 1, throttle on 3) with a ground-station HEARTBEAT.
`fdt_mavlink_udp.c` runs it over UDP.
