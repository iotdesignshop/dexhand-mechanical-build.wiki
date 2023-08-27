# DexHand Electronics Build

# Overview

This page describes the process for hand-building a servo control board based on the Arduino Nano RP2040 Connect Board. When completed, the board nicely fits inside the forearm of the DexHand and has enough plugs and PWM channels for all 18 servos in the DexHand.

![The Assembled Board in Position](https://github.com/iotdesignshop/dexhand-mechanical-build/assets/2821763/c1e74d79-2a47-4df9-bd03-86c806bfa4f2)

# Bill of Materials (BOM)

![IMG_6736](https://github.com/iotdesignshop/dexhand-mechanical-build/assets/2821763/dec3172c-71a5-4401-8d9e-417f536ba946)

Here are the components used in assembling the board and where you can obtain them:

| Component Name | Source |
| -------------- | ------ |
| Arduino Nano RP2040 Connect | [Available from Arduino.cc](https://docs.arduino.cc/hardware/nano-rp2040-connect?queryID=undefined) |
| 6cm x 4cm Universal Protoboard | [Available from Adafruit](https://www.adafruit.com/product/4785) |
| Female 0.1in Pitch Headers | [Available from Adafruit](https://www.adafruit.com/product/598) |
| Male 0.1in Pitch Headers | [Available from Adafruit](https://www.adafruit.com/product/3009) |
| Connector Wiring | Any small wire should do the trick<br>Consider a slightly heavier gauge<br>for the power wires (20 gauge as a ballpark) |

# Build Overview

![IMG_6803](https://github.com/iotdesignshop/dexhand-mechanical-build/assets/2821763/786f14d1-a465-41b1-93b4-1d1e5c7db99b)

The basic gist of what we're trying to do is pretty straight forward. Each servo has 3 pins - +5v, GND, and Signal (PWM control to set the angle). We use our protoboard to create a 5V rail and a GND rail, and then link each of the GPIO pins from the micro to the Signal Wire of the servo. 

The protoboard we selected is just large enough to fit all of this with the Arduino Nano RP2040 Connect board in one tight package. Once mounted inside the arm, you can plug your servo leads in and have everything connected in a tidy way.

The image above shows what the board looks like when it's finished, and shows how the servo plugs in to the board. It's pretty straight forward and easy to build. Full details follow below.


# Build Steps

## Install Female Headers

Take the male headers provided with the Arduino Nano and use them as a template to cut matching female headers. 

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/headers-1.jpeg" width="50%"/><img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/headers-2.jpg" width="50%"/>


Fit everything together temporarily and align to the breadboard. You'll end up with 3 vertical holes on one side, and 4 on the other if you use the specified breadboard. This is ok - just how it works out.

Then flip the board over and solder the pins down on the bottom of the breadboard

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/headers-3.jpg" width="50%"/><img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/headers-4.jpg" width="50%"/>

This is the finished step.

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/headers-5.jpg" width="50%"/>


## Install Male Headers for Servo Connection

The goal of this step is to solder on rows of male headers for our servos to plug onto as pictured below. The servo wiring is YELLOW = PWM Signal, RED = +5V, BLACK = Ground.

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/mheaders4.jpg" width="66%"/>

Start by cutting 6 rows of male headers to length to match the pins of the Arduino Nano. You may find it helpful to hold them in place using some spare female header strips to keep things lined up, and to hold them in place when you flip the board over to solder.

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/mheaders1.jpg" width="50%"/><img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/mheaders2.jpg" width="50%"/>

Solder the headers into place, bridging the top pin of each header to the corresponding pin on the female headers from the previous step. This bridges the pins from the Arduino with the top row of header pins. These pins will be used to control the servos with PWM. 

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/mheaders3.jpg" width="66%"/>


## Create +5V and GND Rails

This is optional, but we chose to pull out the pins from the GND and VIN pins on the Arduino from the points where it might be easy to accidentally short out the board when plugging and unplugging things. 

To do this, pull the +5V pins (middle row) from the headers with GND pins on the Arduino, and pull the GND pin (bottom row) from the VIN pin row. 

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/rails-1.jpg" width="66%"/>

Following that, solder all of the remaining individual pins down, and then use solder to bridge the rows to form the rails.

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/rails-2.jpg" width="50%"/><img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/rails-3.jpg" width="50%"/>

## Connect GND Pins

The Arduino Nano has GND pins on either side of the board, so we connect those to our rails to create our GND. These pins can be identified by the white block silkscreen on the top of the Arduino board. Solder jumper wires between the corresponding pins and the GND rail (lower rail) on each side of the board.

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/gnd-1.jpg" width="50%"/><img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/gnd-2.jpg" width="50%"/>

## External Power and GND Connections

To keep things simple, we run a +5V power wire (using white and red in this photo) to each of the +5V rails on the board (middle row of pins). GND can be connected to either rail as they are bridged via the Arduino board pins.

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/extpower.jpg" width="66%"/>

## Verification - Tone it Out

Using the continuity tone function on your Digital Multimeter, check connection between all the Arduino Pins and the top row of servo pins, the +5V rail, and the GND rail. Also check for any shorts. 

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/tone.jpg" width="66%"/>


## All Done

If you're using the IOT Design Shop modified forearm STL file, there will be a set of integrated standoffs for mounting the board in your DexHand. 

<img src="https://github.com/iotdesignshop/dexhand-mechanical-build/blob/main/docs/images/electronics/alldone.jpg"/>
