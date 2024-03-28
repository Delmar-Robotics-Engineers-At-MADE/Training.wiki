### Overview
This is the robot you will be programming.

### Drivetrain
The drivetrain is composed of 4 Thriftybot Thriftyswerve modules.

These modules use a NEO as the drive motor and a NEO550 as the azimuth motor. Both are powered by SparkMAXes The recommended current limit of the NEO is 40-60A and the recommended current limit of the NEO550 is 20A.

The absolute encoder used on these modules is a CTRE CANCoder. The encoder on module 3 is inverted.
####CAN ID Layout and Organization

The modules and their associated CAN IDs are defined by Cartesian quadrants.
```
          |
     2    |    1
          |
----------|----------
          |
     3    |    4
          |
```
Drive motors are assigned the module numbers: [1,2,3,4] Azimuth motors are assigned 10 + module number: [11,12,13,14] CANCoders are assigned 20 + module number: [21,22,23,24]

While you can certainly write swerve from scratch, the usage of [YAGSL](https://github.com/BroncBotz3481/YAGSL) is highly recommended.