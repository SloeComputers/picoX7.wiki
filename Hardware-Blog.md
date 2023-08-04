### 4th Aug 2023
Obtained some **PreSonus Eris Series 3.5** active studio monitors (£79) to replace the extremely cheap speakers that came with the DAC module. Wow, jaw dropping! Despite their low cost, what a massive improvement they make. Was previously thinking of trying a different DAC module with higher S/N but now not so sure that would make any discernible difference. With these monitors the picoX7 really sings!

The old speakers might be useful "cannon fodder" when I make drastic changes to the sound engine.

### 14th July 2023
The sound doesn't seem quite "bright" enough. Starting to suspect the quality of the small speakers included with the DAC module. Or maybe the amplifier driving them. Will think about measuring the frequency response with a sine wave sweep. TBH the I2S DAC module, which includes both an on-board amplifier and the pair of speakers, only cost £14. I should not be expecting studio quality!

### 13th July 2023
Audio out was looking much more noisy on the scope after moving everything to the breadboard. Wondered if it was a grounding issue. The DAC module was previously mounted directly under the Pico and was able to connect to all the Pico's GND pins. Now it just has a single GND connection. Tried wiring up a couple more GND pins near the pins used for the I2S interface and the noise was greatly reduced. Specifically pins 28 and 33 on the Pico were connected to the corresponding pins on the DAC module. Obviously mounting the Pico back on top of the DAC module would likely be even better!

### 12th July 2023
A breadboard friendly 5-pin DIN socket, two rows of headers and a slightly nicer rail-2-rail op-amp arrived in the post today. This allowed reworking the whole circuit on a breadboard. Previously the circuit was half on the breadboard, half hanging wires. Should invest in an opto-isolator at some point.