# Touch-Sensitive-Buzzer
This repository contains the design, images, and documentation for a touch-sensitive latching alarm system built using a 555 timer IC, transistor, buzzer, and simple discrete components. The circuit detects human touch and activates an audible alarm that stays latched ON until manually reset.

📌 Project Description:-

This embedded electronics project demonstrates a real-world touch-activated alarm circuit using the classic NE555 timer IC with a feedback latch mechanism. When the touch probe is touched by a human finger or conductive object, the circuit activates a buzzer and LED and remains sounding even after the touch is removed — thanks to the latching loop created with a transistor.
It’s a simple, low-cost, and effective demonstration of how basic analog components can be used to build a tactile input sensor and latch-style alarm suitable for personal safety, security, or DIY electronics learning.

🧰 Components Used:-

Below are the main hardware components used in this project:

1.Printed Circuit Board (PCB)
2.NE555 Timer IC
3.BC547 NPN Transistor
4.Buzzer (for audible alert)
5.Resistors (various values)
6.Momentary Push-Button Switch (for reset)
7.Power Supply (5–12 V DC)
8.Wires and connectors

Circuit Overview:-

The core of this alarm is a NE555 timer configured with a latch feedback loop. When the touch probe connected to the trigger pin detects a user’s touch, the output pin of the 555 goes HIGH and drives the buzzer. A transistor feeds the output back to the trigger circuit so the alarm stays ON continuously until the reset button is pressed.

🧩 Working Principle

The operation can be summarized in three simple stages:

1.Touch Detection:
Touching the sensor wire causes a small voltage change at the 555’s trigger input. The timer output goes HIGH, turning on the buzzer and LED.
2.Latching:
A transistor connected between the output and trigger keeps the trigger pin low even after the touch is removed, so the alarm remains ON. This is the latching action.
3.Manual Reset:
Pressing the reset push-button breaks the latch and turns the alarm OFF. The circuit is then ready for the next touch.

🛠️ Applications

This touch-sensitive latching alarm can be used for:
Door security alarms to detect unauthorized opening
Personal safety alarms for bags or personal items
Anti-theft systems for cabinets and drawers
Capacitive touch switches in DIY electronics or robotics
The project demonstrates how analog sensing and simple digital logic can build useful interactive circuits.
