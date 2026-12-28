

\# STM32 Servo Motor Control



Hardware-based servo motor position control using the STM32 NUCLEO-F401RE microcontroller, hardware timers, and pulse-width modulation (PWM).



\## Project Overview



This project demonstrates embedded actuator control using STM32 microcontrollers, STM32 HAL drivers, and physical hardware testing.



A 50 Hz PWM signal is generated using TIM4 Channel 1 to control the position of a micro servo motor.



\## Physical Hardware Implementation



!\[STM32 Experimental Setup](media/edited/hardware\_setup.png)



\*AI-enhanced illustration of the physical experimental setup.\*



\## Hardware Components



| Component | Specification |

|---|---|

| Microcontroller | STM32F401RE |

| Development board | NUCLEO-F401RE |

| Actuator | Micro servo motor |

| Oscilloscope | FNIRSI 2D15P |

| DC power supply | FNIRSI DPS-150P |

| Prototyping | Mini breadboard and jumper wires |



\## Software and Development Tools



\- STM32CubeMX

\- STM32CubeIDE

\- Embedded C

\- STM32 HAL

\- CMSIS

\- ST-LINK debugger

\- Git and GitHub



\## System Architecture



```mermaid

flowchart TD

&#x20;   A\[Computer - STM32CubeIDE] -->|USB / ST-LINK| B\[STM32 NUCLEO-F401RE]

&#x20;   B -->|TIM4 CH1 - PWM| C\[Servo Motor]

&#x20;   D\[DPS-150P DC Power Supply] -->|4.8 V DC| C

&#x20;   B -->|Common Ground| D

&#x20;   B -->|PWM Measurement| E\[FNIRSI 2D15P Oscilloscope]

```



\## Hardware Wiring



!\[STM32 Wiring](media/originals/wiring.webp)



| Servo Wire | Connection | Function |

|---|---|---|

| Orange | STM32 PB6 / D10 | PWM signal |

| Red | DPS positive output | External power |

| Brown | DPS negative and STM32 GND | Common ground |



The servo is powered independently from the STM32. Both devices share a common ground reference.



\## PWM Configuration



| Parameter | Target Value |

|---|---:|

| Timer | TIM4 |

| Channel | Channel 1 |

| GPIO | PB6 |

| Timer clock | 84 MHz |

| Prescaler | 83 |

| Counter period | 19999 |

| Timer resolution | 1 us |

| PWM frequency | 50 Hz |

| PWM period | 20 ms |

| Center pulse width | 1500 us |



\### PWM Frequency Calculation



```text

PWM Frequency = Timer Clock / ((PSC + 1) \* (ARR + 1))



PWM Frequency = 84,000,000 / (84 \* 20,000)



PWM Frequency = 50 Hz

```



\## Servo Position Control



The firmware cycles through three PWM commands, with a two-second delay between each position.



| Pulse Width | Duty Cycle | Command |

|---|---:|---|

| 1300 us | 6.5% | Position 1 |

| 1500 us | 7.5% | Center position |

| 1700 us | 8.5% | Position 3 |



```c

HAL\_TIM\_PWM\_Start(\&htim4, TIM\_CHANNEL\_1);



while (1)

{

&#x20;   \_\_HAL\_TIM\_SET\_COMPARE(\&htim4, TIM\_CHANNEL\_1, 1300);

&#x20;   HAL\_Delay(2000);



&#x20;   \_\_HAL\_TIM\_SET\_COMPARE(\&htim4, TIM\_CHANNEL\_1, 1500);

&#x20;   HAL\_Delay(2000);



&#x20;   \_\_HAL\_TIM\_SET\_COMPARE(\&htim4, TIM\_CHANNEL\_1, 1700);

&#x20;   HAL\_Delay(2000);

}

```



The actual shaft angles depend on the servo model and calibration.



\## Oscilloscope Verification and Experimental Results



!\[PWM Measurement](media/originals/pwm\_waveform.webp)



The PWM signal was verified using the FNIRSI 2D15P digital oscilloscope.



| Parameter | Target | Measured |

|---|---:|---:|

| Frequency | 50 Hz | 50.48 Hz |

| Period | 20 ms | 19.81 ms |

| Center pulse width | 1.50 ms | 1.39 ms |

| Center duty cycle | 7.50% | 7.04% |



Automatic servo position changes were successfully demonstrated on physical hardware.



Further calibration is required to verify pulse-width accuracy, angular displacement, and current consumption.



\## External Power Supply



!\[DC Power Supply](media/originals/power\_supply.webp)



The FNIRSI DPS-150P programmable DC power supply was used to provide an independent 4.8 V supply during the initial servo experiment.



\## Build and Run



1\. Clone this repository.

2\. Open STM32CubeIDE.

3\. Import the existing STM32 project.

4\. Build the firmware.

5\. Connect the NUCLEO-F401RE through ST-LINK USB.

6\. Flash the firmware.

7\. With power off, connect the servo and common ground.

8\. Verify the servo voltage rating and power supply settings.

9\. Enable power and resume program execution.



\## Development Roadmap



\- \[x] STM32 hardware timer configuration

\- \[x] Hardware PWM generation

\- \[x] Oscilloscope signal verification

\- \[x] Physical servo position control

\- \[x] GitHub source code publication

\- \[ ] Servo angle calibration

\- \[ ] Motor current monitoring

\- \[ ] Smooth motion control

\- \[ ] Non-blocking firmware architecture

\- \[ ] UART-based position commands

\- \[ ] Multi-axis actuator control

\- \[ ] NVIDIA Jetson integration

\- \[ ] ROS 2 C++ hardware interface

\- \[ ] MoveIt 2 integration



\## Future System Integration



```mermaid

flowchart TD

&#x20;   A\[NVIDIA Jetson Orin Nano] --> B\[ROS 2 / MoveIt 2 / C++]

&#x20;   B --> C\[Communication Interface]

&#x20;   C --> D\[STM32 Embedded Controller]

&#x20;   D --> E\[Multi-Axis Actuator Control]

&#x20;   E --> F\[Physical Robotic Arm]

```



This project forms part of the development of a physical autonomous mobile manipulator, focusing on embedded actuator control and hardware integration.



\## Image Documentation



The enhanced workbench photograph is provided for illustrative presentation. Original photographs are used for experimental measurement documentation.



\## Author



\*\*Akshat Bansal\*\*



Robotics and Automation Engineering



