# Hardware components

On this page I'll cover the various hardware components in use.

## Arduino

I'm using a generic Arduino Uno R3 to drive the turntable which is a Duinotech brand sourced locally here as part of a starter kit. There's no reason I can think of, however, that a Nano, Mega, or any others would work providing they provide sufficient digital inputs and outputs and have sufficient memory.

The code requires 2 digital inputs (one must be interrupt driven) and 7 digital outputs. Incidentally, the only reason I use A1 for the DCC ACK signal is because I blew the output of my Uno's pin 3.

At the time of writing, when compiled, the sketch uses 15986 bytes of program storage space, and global variables use 1023 bytes of dynamic memory.

## 28BYJ-48 and ULN2003 Stepper motor and controller

The 28BYJ-48 is an inexpensive unipolar stepper motor used in many consumer devices and is an ideal candidate for a small scale turntable. The motor is driven by the ULN2003 controller using 4 pins as outputs from the Arduino in full step mode. The datasheet for the stepper indicates it takes 2048 steps for a full revolution in full step mode, or 4096 steps in half step mode.

While I haven't used the stepper in anger on a fully functioning layout yet, turning an N scale loco on my partially complete bridge deck works well, so I'm confident it will suit at least smaller scale layouts. My aim is to have the bridge deck on wheels running on the pit rail to support the weight, so the stepper will only have rotational forces to work against.

I simply stuck with the pin connections as defined in the datasheet for the specific ULN2003 I purchased, which uses pins 8 through 11.

The important thing to note when initiating the stepper motor object is that the pins aren't referred to linearly from 8 to 11, but rather have a specific order they need to be defined in. I've provided two alternatives in the code depending if you prefer the default direction to be clockwise or anti-clockwise.

## Power supply/voltage regulator

All components in use require 5V DC to operate, and the recommendation for the stepper motor and controller combination is to not use the built-in 5V supply provided by an Arduino as the current requirements may exceed what it can provide which may lead to damaging the Arduino.

I had an LM7805, some strip board, and a 220nF polyester film and 0.1uF ceramic capacitor on hand so chose to make my own voltage regulator circuit as the power supply for all components.

My input voltage is 8.5V DC, which seems odd but turns out to have been the perfect voltage to drive my Rokuhan turnouts reliably while still staying below the recommended 9V DC maximum input for Arduinos.

The voltage regulator simply feeds the 5V pin on the Uno, as well as providing outputs for the ULN2003, dual relay board, hall effect sensor, and DCC decoder circuits. It also provides ground connections for the components.

## DCC Decoder circuit

This is where full credit goes to the team at https://mrrwa.org/ for making all the DCC decoder information for Arduinos readily accessible. There are three designs referred to on their DCC interface page: https://mrrwa.org/dcc-decoder-interface/

I made my own decoder circuit using Wolfgang Kuffer’s design on some strip board as I had most components already on hand except for the two optocouplers (which are dirt cheap). I also didn't want to have to wait for international shipping.

The DCC signal is connected to pin 2 on the Uno as it's an interrupt pin, and the DCC ACK is connected to pin A1 to provide the acknowledge signal when programming in service mode.

## Hall effect sensor

Ready made Arduino compatible hall effect sensors are readily available (and cheap) and I simply connect one of these to pin 3, which sends the input LOW when activated. Note that some appear to have a HIGH active state instead, so the "#define HOME_SENSOR_ACTIVE_STATE LOW" line in the sketch will need to be adjusted to "#define HOME_SENSOR_ACTIVE_STATE HIGH" in order for these to work correctly.

Aside from the input pin, these simply require a 5V and ground connection.

## Dual relay board

I've chosen to use a dual relay board to control the polarity of the bridge deck track as it was simple enough to incorporate into the code with a simple polarity flag, and I don't have a short-circuit detection type auto reverser to perform that function.