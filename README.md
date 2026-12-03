# Raspberry Pi C Programming Examples

A collection of C programs I wrote to learn embedded programming on the Raspberry Pi. Each file is a standalone example that controls one component through the GPIO pins using the WiringPi library.

## Examples

| File | Component | What it does |
|------|-----------|--------------|
| `1.1.1_BlinkingLed.c` | LED | Blinks an LED |
| `1.1.2_rgbLed.c` | RGB LED | Mixes colors with software PWM |
| `1.1.3_LedBarGraph.c` | LED bar graph | Runs odd, even and full LED sequences |
| `1.1.4_7-Segment.c` | 7-segment display | Shows digits through a 74HC595 shift register |
| `1.1.5_4-Digit.c` | 4-digit display | Drives a 4-digit 7-segment display |
| `1.1.6_LedMatrix.c` | LED matrix | Draws patterns on an 8×8 matrix |
| `1.1.7_Lcd1602.c` | LCD 16x2 (I2C) | Prints text on the LCD (I2C address 0x27) |
| `1.2.1_ActiveBuzzer.c` | Active buzzer | Makes the buzzer beep |
| `1.3.1_Motor.c` | DC motor | Controls direction and on/off with a motor driver |
| `1.3.2_Servo.c` | Servo motor | Sweeps the servo from 0° to 180° and back |
| `1.3.3_StepperMotor.c` | Stepper motor | Rotates a stepper motor step by step |

Pin numbers in the code use the **WiringPi** numbering.

## Hardware

- Raspberry Pi 3B / 3B+ / 4 / 400
- microSD card with Raspberry Pi OS
- Breadboard and jumper wires
- Components: LEDs, RGB LED, LED bar graph, 7-segment and 4-digit displays, 74HC595, LED matrix, LCD1602 with I2C module, active buzzer, DC motor with driver, servo, stepper motor with driver

## Getting Started

### 1. Prepare the Raspberry Pi
Install Raspberry Pi OS with [Raspberry Pi Imager](https://www.raspberrypi.com/software/), then build and install WiringPi:

```bash
git clone https://github.com/WiringPi/WiringPi.git
cd WiringPi
./build
gpio -v   # check the installation
```

For the LCD example, enable I2C with `sudo raspi-config` → *Interface Options* → *I2C*.

### 2. Clone the repository
```bash
git clone https://github.com/RmidaAlaa/Raspberry_pi_c_programming_examples.git
cd Raspberry_pi_c_programming_examples
```

### 3. Compile and run an example
```bash
gcc 1.1.1_BlinkingLed.c -o blink -lwiringPi
sudo ./blink
```

Press **Ctrl+C** to stop the program.

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
