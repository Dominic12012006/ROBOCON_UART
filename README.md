# ROBOCON UART Communication Experiments

A collection of embedded communication exercises using UART between
Python-side scripts and microcontroller firmware.

The repository contains separate examples for Arduino and Raspberry Pi
Pico workflows, with embedded C/Arduino sketches and Python/MicroPython
scripts.

## Repository structure

``` text
.
├── ARDUINOUART/
│   ├── arduinouarttask1.py
│   ├── arduinouarttask1embedc.ino
│   ├── arduinouarttask2.py
│   └── arduinouarttask2embedc.ino
└── PICOUART/
    ├── picouarttask1.py
    ├── picouarttask1micropy.py
    ├── picouarttask2
    └── picouarttask2micropy.py
```

## Technologies

-   Arduino / embedded C
-   Raspberry Pi Pico
-   MicroPython
-   Python
-   UART serial communication

## Usage

Choose the folder corresponding to the board and task you are working
with.

1.  Open the matching firmware file in the appropriate embedded
    development environment.
2.  Flash the firmware to the target board.
3.  Run the corresponding Python-side script.
4.  Ensure the serial port and baud-rate settings match the firmware.

The repository contains task-specific examples rather than one universal
application entry point. Exact wiring, board configuration, and serial
settings should be checked in the selected source file before use.
