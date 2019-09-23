# Communication Analysis

## Network

![Network topology][unreliable_node_topology]

## Node

![Block diagram of a Node][hardware_blockdiagram]

### Protocol
Internal communication happens with a few protocols:

* I²C
* USB
* TCP/IP

### Parts
* Shielded cable for I²C
* USB cable (for camera module)

## Master

![Block diagram of a Node][webplatform_blockdiagram]

### Protocol
Master communicates over TCP/IP with the internal network and the outside world

* TCP/IP (Wifi, Internet)


[unreliable_node_topology]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/web/unreliable_node_topology.png
[hardware_blockdiagram]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/general/hardware_blockdiagram.png
[webplatform_blockdiagram]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/web/webplatform_blockdiagram.png