# arduino-4bit-counter
A 4-bit binary counter using 4 Leds. Each Led represents one bit. a1 for 2⁰ a2 for 2¹ a4 for 2² a8 for 2³ and the arduino counts from 0 to 15 in binary then repeats.
Components:
-Arduino Uno
-4x LEDs
-4x 320Ω resistors
-Breadboard + jumper wires

What it does:
Before counting starts, all four LEDs flash three times as a kind of startup signal. Then the counter runs through every value from 0 to 15 displaying each as a binary pattern on the LEDs. Each state stays on for 200ms, with a 600ms pause between numbers so you can actually read them.
Each nuber from 0 to 15 is displayed by explicitly setting the right pins HIGH and LOW. The variable names mirror their bit weight a1 carries the 1s place a2 the 2s and so on .

What i learned:
-Naming a variable properly helps a lot in debuging and understand what you are coding
Coordinating multiple output pins and mapping them clearly to hardware
DEMO:
![ezgif com-optimize (1)](https://github.com/user-attachments/assets/cb02276a-06f3-41f2-a266-ee7705c2b7c7)
