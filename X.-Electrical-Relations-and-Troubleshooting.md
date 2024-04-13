As electronic components interact often with software, it is beneficial for those working with these components to understand the interactions.

### RIO
The roboRIO contains multiple different communication channels. Each one interacts with different devices and APIs.
#### CAN Bus
* Uses 2 wires: Green-Lo/Yellow-Hi.
* This is a chained bus.
* One end of the bus must terminate at the RIO for proper communication unless a CANivore is used.
#### PWM
* PWM is used for PWM output signals.
* Three wires: White-Red-Black OR Yellow-Red-Black(archaic).
* 5V output.
#### DIO
* DIO is used for input signals from digital devices.
* Three wires: White-Red-Black OR Yellow-Red-Black(archaic).
* 5V output.
#### Analog In
* Analog In is used for input signals from analog devices.
* Three wires: White-Red-Black OR Yellow-Red-Black(archaic).
* 0V-5V input range.
#### SPI
* Why?
#### RS-232
* Why?
#### I2C
* No.
#### MXP
* Can serve as more DIO.
* Can host daughterboards.
* Has secondary (and more usable) I2C.
#### RSL
* Two wires.

\