# Glossary

| Term | Meaning |
|---|---|
| **Backlash** | Play between gear teeth. When the motor reverses, it turns through this gap before the output moves |
| **Characterisation** | Measuring how a gear motor behaves, such as its dead-band, speed and backlash |
| **Conformance suite** | Tests that check a servo follows the protocol. The same tests run on the real and virtual servos |
| **Control application** | The Windows program used to command, plot and tune a servo |
| **Control channel** | The connection used to control the simulation. Separate from the servo protocol |
| **Control period** | The fixed time between control steps. Also called a tick |
| **Dead-band** | The range of low motor duty in which the motor does not turn |
| **Drive** | A vehicle's arrangement of servo units, such as tank, Ackermann or holonomic |
| **Duty** | The share of each PWM cycle for which the motor is powered |
| **Fixed point** | Storing fractional numbers as integers with an agreed scale |
| **Gear motor** | The TT motor and its 1:48 gearbox |
| **HIL** | Hardware-in-the-loop: testing with the real servo on the bench |
| **Hunting** | Repeated small movements around a target without settling |
| **Plant model** | The simulation of the gear motor, encoder and motor driver. In control engineering, the *plant* is the thing being controlled |
| **Profile** | The plant model's parameters for one gear motor on one date |
| **Servo unit** | One gear motor, one TB6612FNG channel and one AS5600, treated as a single device |
| **SIL** | Software-in-the-loop: testing the real control code against the plant model |
| **Simulation engine** | The program that runs the firmware's control code against the plant model. It has no window |
| **Virtual servo** | The simulation engine and its window, which together stand in for a real servo |

The project does not use *emulator* for the virtual servo, because it does not reproduce the RP2040 or run its compiled firmware. It also avoids *drivetrain*, which could mean either a gear motor or a whole vehicle's drive.
