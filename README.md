# Raspberry Pi C Programming Examples

> Eleven small, standalone C programs that drive LEDs, displays, a buzzer and motors from a Raspberry Pi's GPIO pins with the WiringPi library.

## Why this repo

Most Raspberry Pi tutorials use Python. These examples do the same jobs in C, close to the hardware: setting pin modes, bit-banging a 74HC595 shift register, generating software PWM, and talking to an I2C LCD byte by byte. Each file is one program built with one `gcc` command, so you can wire one circuit and test one idea at a time.

I worked through these lessons from the SunFounder Raspberry Pi kit in C; the circuits and pin choices follow the kit's wiring.

## Examples

| File | Component | What the code does |
|------|-----------|--------------------|
| `1.1.1_BlinkingLed.c` | LED | Blinks an LED every 500 ms (pin driven LOW = LED on) |
| `1.1.2_rgbLed.c` | RGB LED | Cycles red, green, blue, yellow, purple and cyan with software PWM (`softPwm`) |
| `1.1.3_LedBarGraph.c` | 10-segment LED bar graph | Runs an odd, even, then full chaser sequence on 10 pins |
| `1.1.4_7-Segment.c` | 7-segment display + 74HC595 | Shows hex digits 0–F through a 74HC595 shift register |
| `1.1.5_4-Digit.c` | 4-digit 7-segment display + 74HC595 | Counts seconds (`SIGALRM` timer) and multiplexes the four digits |
| `1.1.6_LedMatrix.c` | 8×8 LED matrix + two 74HC595 | Scans rows and columns through two chained shift registers |
| `1.1.7_Lcd1602.c` | LCD1602 with I2C backpack | Initializes the LCD in 4-bit mode over I2C (address `0x27`) and prints two lines |
| `1.2.1_ActiveBuzzer.c` | Active buzzer | Beeps every 100 ms (pin driven LOW = buzzer on) |
| `1.3.1_Motor.c` | DC motor + driver | Repeats clockwise → stop → anti-clockwise → stop, 3 s each, with two direction pins and an enable pin |
| `1.3.2_Servo.c` | Servo motor | Sweeps 0° → 180° → 0° with software PWM (0.5–2.5 ms pulses in a 20 ms period) |
| `1.3.3_StepperMotor.c` | 4-wire stepper motor + driver | Asks for a direction on the terminal (`c` / `a`), then steps continuously at 15 RPM (2048 steps per revolution) |

All pin numbers in the code use the **WiringPi** numbering, not BCM or physical pin numbers. Run `gpio readall` on the Pi to see the mapping.

## Architecture

Every example has the same shape: initialize WiringPi, configure the pins, then loop. They differ in which WiringPi interface they use to reach the hardware.

```mermaid
flowchart LR
    subgraph Pi["Raspberry Pi (Raspberry Pi OS)"]
        APP["Example program<br/>(one .c file)"]
        subgraph WP["WiringPi library"]
            GPIO["digitalWrite / pinMode"]
            SPWM["softPwm"]
            I2C["wiringPiI2C"]
        end
        APP --> GPIO
        APP --> SPWM
        APP --> I2C
    end

    GPIO --> LED["LED · LED bar graph · buzzer"]
    GPIO --> SR["74HC595 shift register"]
    SR --> SEG["7-segment · 4-digit · 8×8 matrix"]
    GPIO --> DRV["Motor driver"]
    DRV --> DC["DC motor · stepper motor"]
    SPWM --> RGB["RGB LED"]
    SPWM --> SERVO["Servo"]
    I2C --> LCD["LCD1602 (I2C 0x27)"]
```

### How the 74HC595 examples send a byte

The 7-segment, 4-digit and LED matrix examples drive the display through a 74HC595 with three GPIO pins: `SDI` (data), `SRCLK` (shift clock) and `RCLK` (latch clock). The code shifts the byte out MSB first, then latches it:

```mermaid
sequenceDiagram
    participant C as C program
    participant SR as 74HC595
    participant D as Display
    loop 8 times, bit 7 to bit 0
        C->>SR: SDI = next bit
        C->>SR: SRCLK pulse (shift the bit in)
    end
    C->>SR: RCLK pulse (latch)
    SR->>D: 8 outputs update at once
```

The LED matrix example shifts two bytes (column, then row) before one latch, because two 74HC595 chips are chained.

### DC motor example cycle

```mermaid
stateDiagram-v2
    state "Clockwise: EN=HIGH, IN1=HIGH, IN2=LOW" as CW
    state "Stop: EN=LOW" as S1
    state "Anti-clockwise: EN=HIGH, IN1=LOW, IN2=HIGH" as ACW
    state "Stop: EN=LOW" as S2
    [*] --> CW
    CW --> S1: after 3 s
    S1 --> ACW: after 3 s
    ACW --> S2: after 3 s
    S2 --> CW: after 3 s
```

## Tech stack

- C, compiled with `gcc` on the Pi
- [WiringPi](https://github.com/WiringPi/WiringPi): `wiringPi`, `softPwm`, `wiringShift`, `wiringPiI2C`
- Linux signals (`SIGALRM`) for the 4-digit counter

## Hardware

- Raspberry Pi with a 40-pin GPIO header, running Raspberry Pi OS
- Breadboard and jumper wires
- Components used by the examples: LED, RGB LED, 10-segment LED bar graph, 7-segment display, 4-digit 7-segment display, 8×8 LED matrix, 74HC595 shift registers, LCD1602 with an I2C backpack, active buzzer, DC motor with a driver, servo, 4-wire stepper motor with a driver

## Build and run

1. Install Raspberry Pi OS, then build and install WiringPi:

   ```bash
   git clone https://github.com/WiringPi/WiringPi.git
   cd WiringPi
   ./build
   gpio -v   # check the installation
   ```

2. For the LCD example, enable I2C: `sudo raspi-config` → *Interface Options* → *I2C*. Check that the LCD answers at `0x27` with `i2cdetect -y 1`.

3. Clone this repository and compile one example:

   ```bash
   git clone https://github.com/RmidaAlaa/Raspberry_pi_c_programming_examples.git
   cd Raspberry_pi_c_programming_examples
   gcc 1.1.1_BlinkingLed.c -o blink -lwiringPi
   sudo ./blink
   ```

   Examples that use `softPwm` (RGB LED, servo) also need `-lpthread`:

   ```bash
   gcc 1.3.2_Servo.c -o servo -lwiringPi -lpthread
   ```

4. Press **Ctrl+C** to stop a program. The LCD example prints its text once and exits.

## Project structure

```
Raspberry_pi_c_programming_examples/
├── 1.1.x_*.c   # Lights and displays: LED, RGB LED, bar graph, 7-segment, 4-digit, matrix, LCD
├── 1.2.1_*.c   # Sound: active buzzer
├── 1.3.x_*.c   # Motion: DC motor, servo, stepper motor
└── README.md
```

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
