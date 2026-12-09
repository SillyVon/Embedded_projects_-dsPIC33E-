# Embedded Systems Projects (dsPIC33E)

Coursework from the Master’s degree in Robotics Engineering, University of Genoa. Bare-metal C firmware for the dsPIC33EP microcontroller, built step by step from single peripherals up to a remote-controlled buggy.

## Final project: buggy control (`group_16_.X`)

The buggy receives motion commands over UART, drives its motors with PWM and stops when an obstacle is close.

- Two states, *wait for start* and *moving*, toggled by a push button (interrupt with timer debounce)
- 1 kHz main loop
- Interrupt-driven UART with circular buffers and a state-machine message parser
- Timed motion commands using a hardware timer
- Obstacle stop at 20 cm or less (IR sensor), with brake lights
- Distance telemetry at 10 Hz and battery voltage at 1 Hz

### Serial protocol (9600 baud)

| Message | Direction | Meaning |
|---|---|---|
| `$PCCMD,x,t*` | PC → buggy | Run motion `x` for `t` milliseconds |
| `$MACK,1*` | buggy → PC | Command received |
| `$MACK,0*` | buggy → PC | Receive buffer full |
| `$MDIST,d*` | buggy → PC | Obstacle distance in cm |
| `$MBATT,v*` | buggy → PC | Battery voltage in V |

Motion codes: `1` forward, `2` counterclockwise, `3` clockwise, `4` backward.

## Assignments

| Folder | Topic | What it does |
|---|---|---|
| `uart_homework.X` | UART, timers, interrupts | Toggles LEDs from serial commands (`LD1`, `LD2`) and reports the number of characters received |
| `spi_homework.X` | SPI | Reads the magnetometer chip ID and X-axis value |
| `group_16.X` | SPI, UART, scheduling | Reads the magnetometer at 25 Hz, averages 5 samples, computes yaw and sends it at 5 Hz from a 100 Hz loop |
| `ADC_assignment.X` | ADC | Measures battery voltage and IR distance and sends them over UART |
| `PWM_assignment.X` | PWM | Starts and stops the motors with a push button |

## Build and run

1. Install MPLAB X IDE and the XC16 compiler.
2. Open the wanted `.X` folder as a project.
3. Check that the target device matches your board (dsPIC33EP512MU810; the final project is configured for dsPIC33EP256MU810).
4. Build and program the board.
5. Open a serial terminal at 9600 baud.

## Team

Group 16:
- Amani Ghoumrani 
- Yazan Kayali
- Lidia Loubar

Yazan Kayali contributed to all parts of the coursework.
