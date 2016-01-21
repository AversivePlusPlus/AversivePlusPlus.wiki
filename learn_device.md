# The Device interface

The Device interface is used to manage any sensor or actuator.
The main limitation to this is that the sensor or actuator should manipulate only integers or floats.
If the device uses a list of data, like a lidar for example, the device interface can't be used there.

If the device is a sensor it should follow the [`Input` interface](https://github.com/AversivePlusPlus/device/blob/master/include/device/input.hpp).

If the device is an actuator, it should follow the [`Output` interface](https://github.com/AversivePlusPlus/device/blob/master/include/device/output.hpp).

If the device is mode complicated, it can be a mix of sensor and actuator, or even a mix of several actuators or sensors. In this case, the device should be separated into several `Input` and/or `Output`, that can be considered as a simple sensor or actuator.

For example, an advanced servomotor can be controlled in angle, speed, torque, and can return it's angle and torque. In this case, we would have 3 `Output` and 2 `Input` : 
 - ServoAngleOuput
 - ServoSpeedOutput
 - ServoTorqueOutput
 - ServoAngleInput
 - ServoTorqueInput