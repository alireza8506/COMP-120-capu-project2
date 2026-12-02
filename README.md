# COMP-120-capu-project2
# Simon Says

## Overview

This is a memory game built with an Arduino Uno.
The LEDs show a pattern, and the player repeats it using two buttons.
Each correct round adds one random direction to the pattern.

## Components

- Arduino Uno
- Breadboard and jumper wires
- Two LEDs with series resistors
- Two pushbuttons
- Piezo speaker

## Pin Connections

| Component | Pin |

| Green LED (Left) | 11 |
| Red LED (Right) | 9 |
| Left button | A1 |
| Right button | A0 |
| Piezo speaker | 10 |

The buttons use INPUT_PULLUP and connect to GND.
A pressed button reads LOW.
Leave A2 unconnected because it is used to seed the random sequence.

## How to Run

1. Connect the circuit as shown in the pictures.
2. Open simon_says.ino in the Arduino IDE.
3. Select Arduino Uno and the correct port.
4. Upload the code.
5. Press RESET to start a new game.

The Serial Monitor is optional. Set it to 9600 baud to see the game messages.

## How to Play

1. Watch the pattern. Green means Left and red means Right.
2. After the pattern finishes, repeat it using the buttons.
3. Press and release each button separately.
4. Each LED flash lasts 250 milliseconds.
5. You have three seconds for each answer.
6. A correct round plays a success sound and moves to the next level.
7. A wrong answer, pressing both buttons together, or a timeout ends the game.
8. Press RESET to play again.

This version supports up to 100 levels.

## Program Design

An array stores the light pattern.
Separate functions display the pattern, read the buttons, check the answers, and play sounds.
Static local variables remember the pattern, level, and game status.

## Tinkercad Simulation

![Tinkercad circuit](Screenshot%202026-12-01%20180611.png)
## Hardware Circuit

![Hardware circuit](hardware.jpg)

## Group Members

- Alireza
- Liam
- Add other group members here
