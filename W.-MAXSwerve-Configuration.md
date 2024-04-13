Rev has provided a [software template](https://github.com/REVrobotics/MAXSwerve-Java-Template/tree/main) which is complete and functional. All that needs to be done is basic configuration and optional changes.

## Configuration
All configuration that can be done in code is done in `Constants`.

### Drive Constants
`kMaxSpeedMetersPerSecond` should be changed to the maximum allowable speed for the robot.
`kTrackWidth` and `kWheelBase` should reflect the physical dimensions of the robot.
All CAN IDs should be assigned to their corresponding devices.

### Module Constants
`kDrivingMotorPinionTeeth` should be set to the pinion used. If you are not sure which pinion is used, it is the one that cannot be found because they are all currently installed.

   8069: You have 14 teeth.

   8077: You have 12 teeth.
### Voltage Compensation
As an optional step, voltage compensation can be enabled on both motor controllers in `MAXSwerveModule` by calling `enableVoltageCompensation()` set to 12.6.