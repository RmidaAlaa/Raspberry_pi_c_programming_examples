# Raspberry Pi C Examples

A set of small C programs I wrote to learn hardware control on the Raspberry Pi.

| File | Example |
|------|---------|
| `1.1.1_BlinkingLed.c` | Blinking LED |
| `1.1.2_rgbLed.c` | RGB LED |
| `1.1.3_LedBarGraph.c` | LED bar graph |
| `1.1.4_7-Segment.c` | 7-segment display |
| `1.1.5_4-Digit.c` | 4-digit display |
| `1.1.6_LedMatrix.c` | LED matrix |
| `1.1.7_Lcd1602.c` | LCD 16x2 |
| `1.2.1_ActiveBuzzer.c` | Active buzzer |
| `1.3.1_Motor.c` | DC motor |
| `1.3.2_Servo.c` | Servo motor |
| `1.3.3_StepperMotor.c` | Stepper motor |

## Requirements
- Raspberry Pi 3B/3B+/4/400 with Raspberry Pi OS
- WiringPi
- The components listed above, plus jumpers and a breadboard

## Run
```bash
gcc 1.1.1_BlinkingLed.c -o blink -lwiringPi
sudo ./blink
```
