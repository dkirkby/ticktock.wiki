### GPSDO Tx/Rx Direction

It can be difficult to get the Rx/Tx lines correctly placed, here is a guide to get them in the right place.  I'm going to refer to pin numbers rather than the Tx/Rx label because on each pin one device is transmitting and on device is receiving and it is sometimes unclear which one it is!

By experimentation, we know that the GPS receives data on pin 3.  Hold on to that fact!  This means it transmits data on pin 2.  See the annotated image below of the plug that plugs into the GPS RS232 terminal.  Sig = transmit signal and Gnd = ground.

![Data Direction](https://cloud.githubusercontent.com/assets/3489773/8356593/1e97eaac-1b0b-11e5-9476-aee766d1882f.jpg)

So that means that the mcu needs to get a signals to Pin 3 of the RS232 Socket on the GPS and it needs to listen on Pin 2.

WARNING: The image below is an old schematic that does NOT work!  This shows that transmitting on Pin 2 and listening on Pin 3 with a straight through cable does NOT work.
![screenshot](https://cloud.githubusercontent.com/assets/3489773/8356882/ca74132c-1b0c-11e5-8707-9ca619500681.png)

This is why I did the cable bodge making the straight through cable into a null modem cable.  When Pins 2 and 3 are crossed, the mcu is transmitting on Pin 3 and listening on pin 2, which we know from the first figure works :)

So the most recent iteration uses a male header and a crossover (also known as null modem) cable.  To make this work, the MAX232 chip needs to transmit on Pin 2 of the male board header and listen on Pin 3 of the male board header.  The crossover cable flips those pins so on the GPS end the mcu is transmitting on Pin 3 and listening on Pin 2.  See the updated schematic below.
![screenshot](https://cloud.githubusercontent.com/assets/3489773/8357030/9731c38c-1b0d-11e5-986d-2ee5c597fd92.png)

The board reflects the change and should (fingers crossed!) be the correct directions of Tx/Rx.  Again, the crossover cable flips Pins 2 and 3 on the GPS side so the mcu is transmitting on Pin 3 of the GPS RS232 socket and listening on Pin 2, just like in the first working observation.
![screenshot](https://cloud.githubusercontent.com/assets/3489773/8357245/c42b6c98-1b0e-11e5-9d26-03feea038058.png)
