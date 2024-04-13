## From FTC
Due to FRC having a Field Management System (FMS), and the dangerous nature of FRC robots, all code is required to follow a certain structure.

The NI roboRIO used in FRC is likely very underwhelming compared to what you are used to. The [Rev Robotics Control Hub](https://www.revrobotics.com/rev-31-1595/) is relatively powerful and is capable of handling vision tasks by itself. Examining a comparison of the hardware should quickly make the differences noticeable.

Control Hub:
* Processors: RK3328 (Quad-core Cortex-A53) AND TI Cortex M4
* RAM: 1GB LPDDR3
* Storage: 8GB eMMC
* GPU: Mali 450MP4

RoboRIO:
* Processor: Z-7020 (Dual-core Cortex-A9)
* RAM: 256MB DDR3
* Storage: 512MB
* GPU: None

Because of this, processing intensive tasks are done with networked coprocessor units that send data to the RIO via Network Tables.
## From VRC
While both C++ and Python are supported languages, Java receives the most VENDOR and community support.