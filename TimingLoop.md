## ADC Sampling

The free-running ADC mode generates one conversion every 13 ADC cycles.

ADC cycles should be 50-200 kHz for full 10-bit resolution.

ADC cycle is 10MHz / 2^n with prescale n = 1-7:

| Prescale | ADC clk      | t(conv) |
|----------|-------------:|--------:|
| n=1 (2)  | 5000 kHz     | 2.6us   |
| n=2 (4)  | 2500 kHz     | 5.2us   |
| n=3 (8)  | 1250 kHz     | 10.4us  |
| n=4 (16) |  625 kHz     | 20.8us  |
| n=5 (32) |  312.5 kHz   | 41.6us  |
| n=6 (64) |  156.25 kHz  | 83.2us  |
| n=7 (128)|   78.126 kHz | 166.4us |

Only n = 6 and 7 give 10-bit resolution. Assume that pendulum travels at 274mm/s at dead center and that we can store 2000 samples in memory for each swing:

| Prescale | t(conv)  | f(conv)    | buflen  | travel  |
|----------|---------:|-----------:|--------:|--------:|
| n=6 (64) |  83.2us  | ~12.02 kHz | 166.4 ms| ~45.6 mm|
| n=7 (128)| 166.4us  |  ~6.01 kHz | 332.8 ms| ~91.2 mm|
