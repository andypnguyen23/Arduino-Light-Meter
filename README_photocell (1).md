# Photocell Light Meter

Arduino light meter that reads a photoresistor and shows brightness on a row of 8 LEDs, like a bar graph: the brighter the room, the more LEDs turn on. The LEDs are driven through a 74HC595 shift register, so they use only 3 Arduino pins.

Based on the Elegoo UNO R3 starter kit lesson.

## Hardware

- Arduino Uno R3 (Elegoo kit)
- Photoresistor (photocell)
- 1 kΩ resistor for the voltage divider
- 8 LEDs, each with its own 220 Ω resistor
- 74HC595 shift register
- Breadboard and jumper wires

## How it works

- The photoresistor and the 1 kΩ resistor form a voltage divider. The point between them goes to analog pin A0, and the Arduino's 10-bit ADC reads it as a value from 0 to 1023.
- Two values set the input range: `darkValue` (150, the reading with the sensor covered) and `brightValue` (400, the reading with a flashlight on it). Adjust them for your lighting.
- `map()` scales the reading to a level from 0 to 8, and `constrain()` keeps it in that range, so readings outside the calibrated range can't ask for more than 8 LEDs.
- The level becomes an 8-bit pattern with a bitwise shift (`1 << i`), where each bit controls one LED. For example, 3 LEDs lit is `00000111`.
- `shiftOut()` sends the pattern to the 74HC595 over data, clock, and latch lines, and the latch updates all 8 LEDs together.

## Wiring

| Arduino pin | Connects to | Function |
|---|---|---|
| A0 | Junction of photoresistor and 1 kΩ resistor | Light sensor input |
| 12 | 74HC595 DS (14) | Serial data |
| 9 | 74HC595 SHCP (11) | Shift clock |
| 11 | 74HC595 STCP (12) | Latch |
| 5V | 74HC595 VCC (16), MR (10), photoresistor | Power |
| GND | 74HC595 GND (8), OE (13), 1 kΩ resistor | Ground |

74HC595 outputs Q0 to Q7 each go to one LED through a 220 Ω resistor.

## Calibrating

1. Open the Serial Monitor at 9600 baud. The sketch prints each raw reading.
2. Cover the photoresistor and note the reading. Put that in `darkValue`.
3. Shine a bright light on it and note the reading. Put that in `brightValue`.
4. Upload again.

The defaults are 150 (dark) and 400 (bright), which is what worked in my room.

## Run it

1. Wire the circuit as above.
2. Open the sketch in the Arduino IDE.
3. Select Arduino Uno and the right port, then upload.
4. Cover and uncover the sensor to watch the LED bar change.

## What I practiced

- Reading a sensor with the ADC and a voltage divider
- Calibrating and scaling readings with `map()` and `constrain()`
- Building an output pattern with bitwise operations
- Driving 8 outputs from 3 pins with a shift register

## Photo / demo

[Add a photo or short video of the build]
