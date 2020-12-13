# DomoTemp IoT for Sensors

DomoTemp, among the various functions, includes the possibility of remote external sensors.

These sensors, in order to communicate, must comply with an imposed communication protocol and also must send data at regular intervals to the device.

## How Does it Works?

Let's take a request as an example:

`http: // device_ip / sensors / receive? sensor = 1; temp = 15`

As we can see, the sensor makes a request to the 'sensors / receive' url with the sensor and temp parameters where the 'sensor' parameter indicates the sensor number (1/2/3) and 'temp' indicates the temperature to be recorded.

This request must be made every 10 minutes (600000 ms), otherwise DomoTemp deactivates the sensor.


***
### The end user must be able to configure the protocol through the sensor setup interface by indicating the sensor number and the IP address of DomoTemp.