# Intersection Traffic Signaling

Microprocessors and Microcontrollers midterm project (Group A, Project 23).

We made a traffic light system for a two-road intersection with an Arduino Uno. Road A and Road B both have red, yellow and green LEDs, and there is a pedestrian crossing with a red and a green LED and a button. A 7-segment display shows a countdown. We put the lights in a cardboard model of a 4-way intersection.

The main rule is that two roads can never be green at the same time. Between every phase there is 1 second where all lights are red.

## Team

- Betül ALKAN
- Seher KAYA
- Betül KARAKAŞ
- Aslıhan TANYELİ
- Ravza KOÇ

## Folder

- `traffic_controller/traffic_controller.ino` - Arduino code
- `report` - project report (PDF)
- `video` - demo video
- `schematic` - Tinkercad screenshots / schematic

Tinkercad link: (add link here)

## What you need

- Arduino Uno + USB cable
- Breadboard
- 3 red, 2 yellow, 3 green LEDs
- 15 x 220 ohm resistors (8 for LEDs, 7 for the display)
- 1 push button
- 1 digit 7-segment display (common cathode)
- Jumper wires

No extra libraries are needed. We used Arduino IDE 2.3.

## Pins

| Part | Arduino pin |
| --- | --- |
| Road A red / yellow / green | 2 / 3 / 4 |
| Road B red / yellow / green | 5 / 6 / 7 |
| Pedestrian red / green | 8 / 9 |
| Display a, b, c, d | 10, 11, 12, 13 |
| Display e, f, g | A0, A1, A2 |
| Pedestrian button | A3 |

Each LED is connected like this: Arduino pin -> 220 ohm resistor -> LED long leg, and the short leg goes to GND. Every display segment also has its own 220 ohm resistor, and the common pin of the display goes to GND. The button uses two diagonal legs, one to A3 and one to GND (we use INPUT_PULLUP so no resistor is needed). The whole circuit is powered from USB.

## How to run

1. Open `traffic_controller.ino` in Arduino IDE.
2. Tools -> Board -> Arduino Uno.
3. Tools -> Port -> select the port of the Arduino (for us it was COM9).
4. Click Upload.
5. Open Serial Monitor (the magnifier icon on the top right) and set it to 9600 baud if you want to see the logs.

If the upload fails with "cannot open port", close the Serial Monitor and any other program using the port and try again.

## How it works

The code is a state machine. The states are:

STARTUP (3 s all red) -> A_GREEN (8 s) -> A_YELLOW (2 s) -> ALL_RED (1 s) -> B_GREEN (8 s) -> B_YELLOW (2 s) -> ALL_RED (1 s) -> back to A_GREEN

We don't use delay() anywhere, only millis(). Because of this the button is read all the time and a press is never missed.

When you press the pedestrian button, the request is saved and the display shows P. The current green is not cut. After the next yellow and the all-red second, the pedestrian light is green for 7 s, then blinks for 3 s, and then the next road continues. The display counts down during green phases and during the pedestrian phase.

There is also a safety check (isSafe()) before the LEDs are written. If two directions would be open at the same time, the system goes to FAULT mode: both yellows blink, the display shows E, and it stays like that until reset.

## Testing

You can type these in the Serial Monitor:

- `s` - prints how many pedestrian crossings and cycles happened
- `x` - safety test, forces a second green in the code. The system should go to FAULT and the LEDs should never show two greens.

Other things we tested:

- Pressing the button while a road is green -> pedestrian phase comes after the yellow
- Pressing RESET during green -> starts again with 3 s all red
- Holding the button for more than 8 s -> "pedestrian button stuck" is printed
- Pressing the button many times during the pedestrian phase -> extra presses are ignored

## Problems we had

- At first nothing lit up because the code was not uploaded (port problem).
- The pedestrian green never came on because the button wire was not connected to A3.
- Some numbers looked wrong on the display because two segment wires were swapped.

All of them were wiring/setup problems, the code itself worked the same as in Tinkercad.
