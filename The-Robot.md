### Overview
This is the robot you will be programming.
![](https://github.com/Delmar-Robotics-Engineers-At-MADE/ChumChucker3-2024/blob/748a307cb8eb3f02b38c9ecfe2148223e5ad9e16/images/6b30a7c7d9c88d0c644a29b3a1c8c2af2e41b692.png)
It contains three subsystems:
* Drivetrain
* Intake
* Forks

Details will be provided on each of these subsystems.

#### General Configuration Information
* All motors are controlled via CAN.
* Physical limit switches report `true` when not pressed and `false` when not pressed. The best way to use these is often in the format of `!m_limitSwitch.get()`.
* CIM-class motors (CIM, Venom, NEO, Falcon500, NEO Vortex, Kraken X60) should be given current limits between 40A and 60A.
* NEO550 current limits should not exceed 20A.
* The robot will be controlled by a Logitech F310. The controller class used for this should be `CommandXboxController` or a class that extends it.
* Do not use PhoenixPro features. We do not have a license for that.
 
### Drivetrain
The drivetrain is composed of 4 Thriftybot Thriftyswerve modules.

These modules use a NEO as the drive motor and a NEO550 as the azimuth motor. Both are powered by SparkMAXes The recommended current limit of the NEO is 40-60A and the recommended current limit of the NEO550 is 20A.

The absolute encoder used on these modules is a CTRE CANCoder. The encoder on module 3 is inverted.
#### ID Layout and Organization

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

### Intake
The intake is a simple roller mechanism that is able to handle CUBES and CARGO(2022). Power is provided by 1 Falcon500 (motor controller is TalonFX). A limit switch is used to detect the presence of a gamepiece inside the intake. When a gamepiece is detected, the intake should stop.

The intake must be able to:
* Spin in a direction to intake gamepieces.
* Spin in a direction to eject gamepices.
* Hold position and resist forceful removal of gamepices.

#### ID Layout and Organization
The TalonFX is assigned CAN ID [5]. The limit switch is assigned DIO [0].

### Fork
The fork was originally a climbing mechanism, but it cannot actually do that because physics. Instead this will be used as a generic subsystem requiring position control. Power is provided by a NEO (motor controller is SparkMAX) connected to a DART linear actuator. The axle of the mechanism is very difficult to service, therefore, we will not be installing an absolute encoder. Instead, the NEO internal encoder will be used to report position values and a limit switch will be used to home the subsystem.

The fork must be able to:
* Run to the limit switch, stop, and reset the encoder value.
* Run to specified positions at the push of a button.
* Not exceed extension limits.

#### ID Layout and Organization
The SparkMAX is assigned CAN ID [6]. The limit switch is assigned DIO [1].

### Controller
The controller to be used is a [Logitech F310](https://www.logitechg.com/en-us/products/gamepads/f310-gamepad.940-000110.html). Use `CommandXboxController` or a class that extend it.

Control Layout:
* Left Stick(Y,X): Translation
* Right Stick(X): Rotation
* X: Lock drivetrain to x
* Bumpers: Intake in
* Triggers: Intake out
* POV Up: Fork up
* POV Down: Fork down