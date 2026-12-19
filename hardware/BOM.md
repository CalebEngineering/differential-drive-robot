# Bill of Materials

Prices in CAD. (Incomplete)

## Kits
| ID | Kit | Contents used on the robot | Cost | Source | Status |
|---|---|---|---|---|---|
| K1 | Smart Car Kit for STEM Projects (Mixitech-US): 12 V 200 RPM encoder gear motor + 65 mm wheel + mounting bracket | D1, D3, M1 | _TBD_ | Amazon | Have |
| K2 | Miuzei Electronics Component Kit with breadboard | E4 (breadboard, jumpers, resistors for prototyping) | _TBD_ | Amazon | Have |

## Control electronics
| ID | Qty | Part | Part number | Function | Key specs | Cost | Source | Status |
|---|---|---|---|---|---|---|---|---|
| E1 | 1 | STM32 Nucleo-64 board | NUCLEO-F446RE | Low-level motor control (PWM, encoders, PID) | Cortex-M4F 180 MHz, 3.3 V logic, on-board ST-LINK | _TBD_ | Amazon | Have |
| E2 | 1 | Raspberry Pi 5 | Raspberry Pi 5, 2 GB RAM | High-level computer: ROS 2, LiDAR, SLAM | 5 V / up to 5 A, 2 GB RAM | _TBD_ | Amazon | Have |
| E3 | 1 | Raspberry Pi 5 active cooler | – | Keeps Pi 5 from throttling under SLAM load | 30 mm PWM blower, aluminium heatsink | _TBD_ | Amazon | Have |
| E4 | 1 | Breadboard + jumper wires | – | Prototyping connections during bring-up | | K2 | Kit K2 | Have |
| E5 | 1 | microSD card | Lexar E-Series 64 GB microSDXC UHS-I | Pi 5 OS and data storage | 64 GB | 31.99 | Amazon | Have |
| E6 | 1 | USB-A to Mini-B cable, 3 ft | UGREEN | Programming and serial link to the Nucleo | USB 2.0 | _TBD_ | Amazon | Have |

## Drivetrain
| ID | Qty | Part | Part number | Function | Key specs | Cost | Source | Status |
|---|---|---|---|---|---|---|---|---|
| D1 | 2 | DC gearmotor with Hall encoder | JGA25-371 DC12V 200RPM (SKU GS20179-03) | Drive wheels | 12 V, ~200 RPM no-load. Encoder CPR: _TBD (measure)_. Gear ratio: _TBD_ | K1 | Kit K1 | Have |
| D2 | 1 | Dual-channel motor driver | Cytron MDD3A | Drives both motors from STM32 PWM | 4–16 V, 3 A cont. / 5 A peak per channel, 3.3 V logic OK, PWM ≤ 20 kHz | _TBD_ | _TBD_ | Have |
| D3 | 2 | Robot wheel, 65 mm | – | Drive wheels | 65 mm diameter (needed for odometry) | K1 | Kit K1 | Have |
| D4 | 1 | Swivel caster, 2" with brake | YIUBCZOQI (set of 4) | Passive third contact point | 360° swivel | _TBD_ | Amazon | Have |

## Mechanical
| ID | Qty | Part | Part number | Function | Key specs | Cost | Source | Status |
|---|---|---|---|---|---|---|---|---|
| M1 | 2 | Motor mounting bracket | – | Mounts D1 to the chassis | | K1 | Kit K1 | Have |
| M2 | 1 | Chassis | _TBD_ | Holds everything | | _TBD_ | _TBD_ | Not chosen |

## Power
| ID | Qty | Part | Part number | Function | Key specs | Cost | Source | Status |
|---|---|---|---|---|---|---|---|---|
| P1 | 1 | 3S LiPo battery (2-pack, 1 in use + 1 spare) | Zeee 3S 2200 mAh 50C shorty, XT60 | Main power | 11.1 V nominal, 12.6 V full, ~9.9 V min | _TBD_ | Amazon | Have |
| P2 | 1 | LiPo balance charger | B3 2S/3S AC charger | Charging (bench equipment, not on robot) | 10 W, XH balance plugs | _TBD_ | Amazon | Have |
| P3 | 1 | Inline blade fuse holder (5-pack) | AOGEWON 12 AWG waterproof, standard blade | Protects wiring from a short at the battery | Standard (ATC/ATO) blade | _TBD_ | Amazon | Have |
| P4 | 25 ft | 12 AWG 2-conductor wire, red/black | CCA speaker wire | Battery and motor power wiring | Copper-clad aluminium | 19.20 | Amazon | Have |
| P5 | 1 | 5 V buck converter | _TBD_ | Logic power for Pi 5 / Nucleo | 5 V, 5 A | _TBD_ | _TBD_ | Not chosen |
