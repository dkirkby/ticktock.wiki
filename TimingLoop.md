## ADC Sampling

The free-running ADC mode generates one conversion every 13 ADC cycles.

ADC cycles should be 50-200 kHz for full 10-bit resolution.

ADC cycle is 10MHz / 2^n with prescale n = 1-7:

| Prescale | ADC clk  |
|----------|---------:|
| n=1 (2)  | 5000 kHz |
| n=2 (4)  | 2500 kHz |
| n=3 (8)  | 1250 kHz |
| n=4 (16) |  625 kHz |
| n=5 (32) |  312.5 kHz |
| n=6 (64) |  156.25 kHz |
| n=7 (128)|   78.126 kHz |
