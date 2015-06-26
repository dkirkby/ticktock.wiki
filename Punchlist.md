### Changes for final PCB

- [x] Move 10uF cap closer to FTDI chip (Commit: c462c1e)
- [x] Eliminate traces under BMP180 and extend pads outside footprint (Commit: 6d76d1d)
- [ ] Add silkscreen (including marker for SPI polarity)
- [x] Swap TX0 and RX0 (Commit: 2d87be4)
- [x] Use [this cable](http://www.amazon.com/Serial-Modem-Cable-Female-RS232/dp/B0026KE4CM/ref=sr_1_33?ie=UTF8&qid=1434837167&sr=8-33&keywords=null+modem+db9) (Commit: df44b6a)
- [x] Replace BMP180 with [BME280](http://www.bosch-sensortec.com/de/homepage/products_3/environmental_sensors_1/bme280/bme280_1), which includes integrated humidity sensor (or add separate Honeywell RH sensor, as in prototype?) (Commit: 6d76d1d)
- [x] Measure power consumption: ok with USB? (Has been working so far)
- [ ] Add keep-away under metal coax connector bodies
- [x] Remove BMP carrier board header (Commit: c064239)
- [x] Pull RS232 connector back to PCB edge (Commit: c064239)
- [ ] Finalize diode amplifier feedback (100K?) and capacitance (XX ohms has been working so far)
- [ ] Add pushbutton tied to unused digital input (eg, to trigger bootloader) ?
- [ ] Add regulator for board power (or is FTDI output already regulated)?
- [ ] Add voltage reference for ADC?
- [ ] Remove PWM option for changing IR output level? (Wont fix in hardware because this has been tested, don't use PWM in software)
- [ ] Add header or connector for optional ADC inputs (will need to figure out how these are powered relative to ADC ref)

Note: Thanks to [Makezine](http://makezine.com/projects/make-36-boards/make-your-own-dmn-board-part-3-silkscreen-and-gerbers/) for the board tips.