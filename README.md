# SmartBar — Automated Electro-Mechanical Beverage Dispenser

A closed-loop beverage dispenser: a cup rides a **lead-screw linear axis** to the selected station, where **servo-driven dry-ingredient dispensers** and **air-pump liquid dispensers** fill it. It is controlled over Bluetooth by an **STM32F303RE** running **FreeRTOS**, with custom PCBs, a laser-cut MDF enclosure and a MATLAB-identified PID position loop.

This repository (`SmartBarCOM`) holds the STM32 firmware. This README also documents the mechanical, electrical and control design, because the firmware only makes sense with the machine around it. The other project repositories are in the [Smart-Bar GitHub organization](https://github.com/Smart-Bar).

<p align="center">
  <img src="docs/images/mdf_enclosure_assembled.jpg" alt="Assembled laser-cut MDF enclosure of the SmartBar" width="60%"/>
</p>

> Built as a 3-person team project for the *Advanced Embedded Systems Design* course at Tecnológico de Monterrey (2024). This is the second iteration of a previous SmartBar prototype; see [what changed from v1](#what-changed-from-v1).

## My contribution

| Area | What I did |
| :-- | :-- |
| **PCB** | Designed both board revisions (Rev 1 and Rev 2) in Autodesk Fusion, ordered them from JLCPCB, and soldered and wired the final assembly. |
| **Enclosure** | Co-designed the 7-part interlocking MDF enclosure in SolidWorks with Ana Valeria Guzmán Vázquez, then laser-cut and assembled it. |
| **Linear axis** | Built the lead-screw axis (motor, coupling, screw, guides, H-bridge wiring). |
| **Control** | Collected the PWM-vs-RPM data, identified the motor model and tuned the PID gains in MATLAB. |
| **Firmware and app** | Contributed to the firmware and to the Bluetooth control app; the team shared this work. |

Teammates: Ana Valeria Guzmán Vázquez and Erick Daniel Ortiz Cervantes.

## System at a glance

| | |
| :-- | :-- |
| **MCU** | STM32F303RE (Nucleo-F303RE), 72 MHz, STM32CubeMX/HAL, FreeRTOS (CMSIS-RTOS v2) |
| **Link** | HC-05 Bluetooth module on USART3 (interrupt-driven); USART2 (ST-Link virtual COM port) as debug console |
| **Linear axis** | 12 V GM 25-370 DC gearmotor (330 RPM, integrated quadrature encoder) → lead screw, driven by an L298N H-bridge |
| **Dry dispensers** | SG90 servos (50 Hz PWM, 2.5–12.5 % duty = 0–180°) turning 3D-printed nested cylinders |
| **Liquid dispensers** | Air pumps (1 kHz PWM) switched by A2222 transistor stages; the pump stays out of the liquid |
| **Signal routing** | One 8-channel multiplexer selects the PWM source and one 8-channel demultiplexer routes it to an actuator, so one PWM channel can drive several servos and pumps |
| **Enclosure** | 60 × 35 × 40 cm (±0.3 cm) laser-cut MDF; 7 distinct parts, some mirrored |
| **Toolchain** | CMake + `arm-none-eabi-gcc` |

## 1. Mechanical design

### Lead-screw linear axis

The cup travels on a single-motor lead screw. The v1 axis was a belt driven by two motors. The belt was not perfectly straight, so it ran off-track, created friction and forced the motors. The screw needs only one motor and has no belt alignment problem. An integrated encoder gives the cup position directly; v1 used ultrasonic sensors, which gave inconsistent readings. The axis runs from an adjustable external supply so its maximum speed can be capped.

<p align="center">
  <img src="docs/images/linear_axis_bench.jpg" alt="Benchtop lead-screw linear axis with GM 25-370 motor, L298N driver and breadboard wiring" width="45%"/>
  <img src="docs/images/linear_axis_wiring.png" alt="Wiring diagram of the motor, encoder and L298N" width="52%"/>
</p>

*Left: first bench build of the axis. Right: wiring of the motor, encoder and L298N (the Arduino in the drawing stands in for the STM32F303).*

### Enclosure

Before modelling, we measured the axis and the heights of 8, 12 and 16 oz cups so the C-shaped side panels leave room for the cup. The sides cover the motor and the ends of the axis, so the only open path is the axis travel. The panels are cut from MDF sheet and joined with finger-joint tabs, plus white glue for strength. The enclosure is 60 × 35 × 40 cm.

The first cut had a small error in the underside holes for the dispensing tubes. We fixed it by opening them with a 15/64" drill bit to match the chosen tube.

| SolidWorks model | Laser-cut layout (rendered) | Assembled |
| :---: | :---: | :---: |
| <img src="docs/images/cad_solidworks_enclosure.png" width="260" alt="SolidWorks model of the enclosure"/> | <img src="docs/images/cad_lasercut_render.png" width="260" alt="Render of the finger-jointed MDF enclosure"/> | <img src="docs/images/mdf_enclosure_assembled.jpg" width="260" alt="Assembled MDF enclosure"/> |

### Servo dispensers

Each dry-ingredient dispenser is two nested 3D-printed PLA cylinders (two prints of each part). One cylinder is slightly smaller so it can rotate inside the other. The outer edge of the inner cylinder and the inner edge of the outer one were sanded so they do not jam, then the holes were drilled and the servo horn attached with instant adhesive.

<p align="center">
  <img src="docs/images/printed_servo_dispensers.jpg" alt="3D-printed PLA nested dispenser cylinders for the SG90 servos" width="45%"/>
</p>

## 2. Electronics

The v1 prototype used jumper wires throughout, which caused delays from bad connections and disconnected wires that went unnoticed. v2 replaces them with a custom PCB that carries the Nucleo, the Bluetooth module, the multiplexer and demultiplexer, and the servo and pump connectors.

Each revision started as a whiteboard sketch, then became a schematic in Autodesk Fusion, and was fabricated by JLCPCB. Rev 1 cost about US$8 including shipping. Testing Rev 1 found incorrect connections, so I redrew the connections on a whiteboard before the next design to avoid repeating the mistakes. Rev 2 fixed the pinout and added the missing parts.

| Rev 1 (initial bring-up) | Rev 2 | Schematic (Fusion) |
| :---: | :---: | :---: |
| <img src="docs/images/pcb_rev1_green.jpg" width="260" alt="Rev 1 green PCB"/> | <img src="docs/images/pcb_rev2_black.jpg" width="260" alt="Rev 2 black PCB"/> | <img src="docs/images/schematic_fusion.png" width="260" alt="Fusion schematic of the SmartBar board"/> |

<details>
<summary>Design sketches and board layout</summary>

| Rev 1 sketch | Rev 2 sketch | Board layout |
| :---: | :---: | :---: |
| <img src="docs/images/whiteboard_rev1_sketch.jpg" width="200" alt="Whiteboard sketch for Rev 1"/> | <img src="docs/images/whiteboard_rev2_sketch.jpg" width="320" alt="Whiteboard sketch for Rev 2"/> | <img src="docs/images/pcb_layout_fusion.png" width="260" alt="Fusion PCB layout"/> |

</details>

### Signal routing

One PWM channel feeds several actuators. The three MUX select pins choose which of the PWM sources is active, and the three DMUX select pins route it to one of 8 outputs. This replaced v1's one-pin-per-actuator wiring and keeps the number of MCU pins low.

### Pin map

<p align="center">
  <img src="docs/images/cubemx_pinout.png" alt="STM32CubeMX pinout of the STM32F303RETx" width="55%"/>
</p>

| Pin | Function |
| :-- | :-- |
| PB10 / PB11 | USART3 TX / RX to the Bluetooth module |
| PA2 / PA3 | USART2 TX / RX (ST-Link virtual COM port, debug console) |
| PC7 (TIM3 CH2) | PWM1: 50 Hz (prescaler 5625, ARR 255) for servos |
| PB14 (TIM15 CH1) | PWM2: ~1 kHz (prescaler 282, ARR 255) for air pumps |
| PB9 (TIM17 CH1) | PWM3: ~500 Hz (prescaler 565, ARR 255) for the axis motor |
| PA4, PA1, PA0 | MUX select A, B, C |
| PB0, PC1, PC0 | DMUX select A, B, C |
| PC9 / PC8 | H-bridge enable A / B (axis direction) |
| PB8 (EXTI) / PC6 | Encoder channel A (interrupt) / channel B |

TIM16 runs as a free-running microsecond counter, used for timed actuation and the PID loop timing.

## 3. Motor characterization and PID control

I did not guess the gains. I logged **3,808 PWM-vs-RPM samples** from the loaded axis, imported them into MATLAB System Identification, and fitted a second-order model. I then tuned a PID controller on that model with MATLAB's PID Tuner:

| Parameter | Value |
| :-- | :-- |
| Kp / Ki / Kd | 0.55273 / 0.30508 / 0.052222 |
| Rise time | 4.4 s |
| Settling time | 13.8 s |
| Overshoot | 5.38 % |
| Phase margin | 72.6° at 0.368 rad/s (closed loop stable) |

These figures come from the tuner's step response on the identified model, not from measurements on the machine.

| Identification data (PWM in, RPM out) | PID Tuner step response | Tuner parameters |
| :---: | :---: | :---: |
| <img src="docs/images/matlab_sysid.png" width="260" alt="MATLAB System Identification time plot of input and output signals"/> | <img src="docs/images/matlab_pid_step_response.png" width="300" alt="PID Tuner step response"/> | <img src="docs/images/matlab_pid_gains.png" width="220" alt="PID Tuner controller parameters and performance"/> |

**Known limitation: stiction near the setpoint.** On the real axis the load needs a minimum drive voltage to move. As the PID output falls close to the target, the motor can stall just short of it and block the next command. The mitigation is a 10 % tolerance band on the encoder position (`PID_THRESHOLD` in `Core/Src/cli.h`) and a manual command line for moving the axis and actuators by hand. In the early PID tests of the axis, the cup moved about 14 cm and then spent 10 s or more correcting its position, which is why the tuning and tolerance work was needed.

## 4. Firmware

Firmware is C using STM32CubeMX/HAL and FreeRTOS. It is organised around one interrupt-driven command pipeline.

<p align="center">
  <img src="docs/images/firmware_flowchart.png" alt="Flowchart: USART3 interrupt, ParseCommand, circular buffer, ExecuteCommand task" width="85%"/>
</p>

- **Receive.** A USART3 interrupt collects one character at a time (backspace and Enter handled, echoed to USART2). On Enter, `ParseCommand` tokenizes the line into a command and flag/value pairs and pushes it into a 16-entry circular buffer (`writeIdx` advances).
- **Execute.** The single FreeRTOS task, `ExecuteCommand`, consumes the buffer in arrival order (`readIdx` advances), so new commands can arrive while one is still running.
- **Position feedback.** Encoder channel A raises an external interrupt; the handler reads channel B and updates the position count (580 pulses per output revolution).
- **PID loop.** `ExecutePID` runs a PID (anti-windup clamp on the integral) every 20 ms and drives the H-bridge direction pins plus a PWM duty on TIM17.
- **Why one task.** v1 ran FreeRTOS on a FRDM-KL25Z, whose RAM allowed only about two tasks. v2 moved to the STM32F303RE, and moving communication into a USART interrupt left a single execution task.

### Command line (`Core/Src/cli.h`)

A command is a name followed by flags, which makes testing and debugging each actuator from a terminal or the Bluetooth app simple.

| Command | Meaning |
| :-- | :-- |
| `PWM -i 2 -o 4 -d 100 -t 5` | Select PWM source 2 (1 kHz), route it to DMUX output 4 (second air pump), 100 % duty, for 5 s. Without `-t` the signal stays on until another command changes it. |
| `PID -t 33` | Move the axis target to 33 motor revolutions (the dry-ingredients station). |

The command line is a header file included by `main.c`, so adding commands or flags does not change the FreeRTOS structure.

## Building and flashing

You need CMake ≥ 3.22, Ninja, and `arm-none-eabi-gcc`. The repository includes CMake presets and a VS Code setup.

```bash
cmake --preset Debug
cmake --build --preset Debug
```

Flash the resulting `build/Debug/SmartBarCOM.elf` to a Nucleo-F303RE with STM32CubeProgrammer or the VS Code launch configuration. Connect a terminal to the ST-Link virtual COM port (USART2) for the debug console, and pair a phone or PC with the HC-05 for the command line.

## Repository layout

```
.
├── Core/
│   ├── Inc/              # CubeMX headers, FreeRTOS config
│   └── Src/
│       ├── main.c        # peripherals, UART/encoder ISRs, mux routing, ExecuteCommand task
│       └── cli.h         # command parsing, circular buffer, PWM and PID commands
├── Drivers/, Middlewares/  # STM32 HAL/CMSIS and FreeRTOS (vendor code)
├── docs/images/          # photos, plots and diagrams used in this README
├── SmartBarCOM.ioc       # STM32CubeMX project
└── CMakeLists.txt, CMakePresets.json, cmake/
```

## What changed from v1

| | v1 | v2 (this repo) |
| :-- | :-- | :-- |
| Board | FRDM-KL25Z (RAM limited the RTOS to ~2 tasks) | STM32 Nucleo-F303RE |
| Axis | Two-motor belt, misaligned, high friction | Single-motor lead screw with encoder |
| Position sensing | Ultrasonic sensors (inconsistent readings) | Quadrature encoder + PID |
| Wiring | Jumper wires | Custom PCB (2 revisions) |
| Structure | Illustration-paper sheets, weak | Laser-cut MDF, 7 parts, finger joints |
| Actuator pins | One pin per actuator | One PWM channel through MUX/DMUX |
| Version control | None | GitHub organization |

## Lessons from bring-up

- **Cold solder joints looked like noise.** Poor joints on the PCB caused erratic switching on the MUX and DMUX lines. They were found late, which cost more integration time than it should have. Inspect joints early, before suspecting firmware.
- **Servo PWM noise.** A capacitor between signal and ground on each servo line cleaned up the PWM that sets position.
- **Breadboard results are not conclusive.** With breadboard jumpers it was impossible to tell whether a fault came from a connection, a component or the breadboard itself, which is the reason for moving to a PCB.

## Limitations and next steps

- Liquid is metered by pump run time at full speed; there is no flow or level sensing.
- The axis stops at 90 % of the target rather than at the target, and settles slowly. Better friction compensation or a position-hold stage would tighten this.
- The prototype is sized for small volumes; more dispensing positions are planned.

## License

[MIT](LICENSE)
