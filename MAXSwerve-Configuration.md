Rev has provided a [software template](https://github.com/REVrobotics/MAXSwerve-Java-Template/tree/main) which is complete and functional. All that needs to be done is basic configuration and optional changes.

## Configuration
All configuration that can be done in code is done in `Constants`.

### Drive Constants
`kMaxSpeedMetersPerSecond` should be changed to the maximum allowable speed for the robot.
`kTrackWidth` and `kWheelBase` should reflect the physical dimensions of the robot.
All CAN IDs should be assigned to their corresponding devices.

### Module Constants
`kDrivingMotorPinionTeeth` should be set to the pinion used.