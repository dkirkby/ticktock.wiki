# Wiring
The sensor block has six wires coming out of it.  Two for the thermistor, two for the Photodiode, and two for the LED.

## LED
The Infrared LED is a two pin device that produces the beam of light measured by the photodiode.  The pin closer to the tab that sticks out from the package is the cathode.  The other pin is the anode and is connected to the case.

## Photodiode
The Photodiode is a three pin device that measures the light from the LED.  Unlike the LED, the pin closest to the tab is the anode.  The middle pin is unused and can be clipped very short.  The last pin is the cathode and is connected to the case.

## Thermistor
The thermistor is a non-polar temperature measurement device.  One pin is grounded and the other is connected to a current source.  The microcontroller measures the voltage drop across the thermistor which can be used to calculate the temperature.  It doesn't matter which pin is connected to the current source.

## Cable
The block cable bundles all the wires together and sends them to the board on a Mini-DIN-6 male connector.  The pinout is shown below.  The wires inside the cable used in this project are color coded.

* Pin 1 (Black) is connected to the LED anode
* Pin 2 (Brown) is connected to the LED cathode (tab)
* Pin 3 (Red) is connected to Photodiode anode (tab)
* Pin 4 (Orange) is connected to the Thermistor
* Pin 5 (Yellow) is connected to ground
* Pin 6 (Green) is connected to ground

![Mini-DIN-6 Pinout](http://www.i2cchip.com/minidin_male_large.gif)

# Mechanical Modifications

The sensor block was originally machined to give a tight fit on the TO-46 metal case of the IR LED and photodiode. However, since the cases in the two packages are electrically connected to the anode (LED) and cathode (photodiode), this creates a short circuit in the amplifier circuit unless we bias the whole block. Instead, we have increased the size of the holes as follows:
 * TO-46 OD is 0.178-0.188" (from datasheet)
 * enlarge hole using #7 drill bit = 0.201"
 * allows for 9mil of insulation
 * 3M polyimide tape #5413 is 2.7mil thick, so a 3x wrapping should give a good fit