# DomoTemp IoT for Actuators

Domotemp, in order to communicate with the remote actuators, has its own protocol which must be entered in the target device.


This system ensures universal compatibility between all devices.

## How Does it Work?

The DomoTemp IoT Protocol is open source. it uses the HTTP system to communicate between devices.

Whenever DomoTemp intends to switch on or off a remote actuator, it executes the HTTP request to this URL:

`http: // device_ip / domotemp? s = 1`

parameter 's' indicates the status to be set

1 = ON

2 = OFF

An 'OK' is enough to reply to the command.