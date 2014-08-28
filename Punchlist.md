# Changes for final PCB

* Move 10uF cap closer to FTDI chip
* Eliminate traces under BMP180 and extend pads outside footprint
* Add silkscreen (including marker for SPI polarity)
* Swap TX0 and RX0
* Add RH sensor
* Measure power consumption: ok with USB?
* Add keep-away under metal coax connector bodies
* Remove BMP carrier board header
* Pull RS232 connector back to PCB edge
* Select RS232 gender and Tx/Rx swap to match most commonly available RS232 cable type
* Finalize diode amplifier feedback (100K?) and capacitance
* Add pushbutton tied to unused digital input (eg, to trigger bootloader) ?
* Add regulator for board power (or is FTDI output already regulated)?
* Add voltage reference for ADC?
* Remove PWM option for changing IR output level?