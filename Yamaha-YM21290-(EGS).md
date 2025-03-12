## Registers

In the DX7 the EGS is decoded at address 0x3000.

|Offset|Size (bytes)|Dimension(s)|AJXS Name|Fields|Scale|Description|
|---|---|---|---|---|---|---|
|0x00|2|16|P_EGS_VOICE_FREQ|[15:2]|0 to 19199 cents |Pitch for each voice|
|0x20|2|6|P_EGS_OP_FREQ|[15:2] Q4.10 frequency [0] fixed not ratio|0 to 19199 cents|Operator pitch and mode|
|0x30|1|6|P_EGS_OP_DETUNE|[3] sign [2:0] magnitude||Operator detune|
|0x40|1|6 x 4|P_EGS_OP_EG_RATES|[5:0] rate||Operator amplitude EG rates|
|0x60|1|6 x 4|P_EGS_OP_EG_LEVELS|[5:0] attenuation||Operator amplitude EG levels|
|0x80|1|6 x 16|P_EGS_OP_LEVELS|[7:0]|0 to 95.625|Operator levels for each voice|
|0xE0|1|6|P_EGS_OP_SENS_SCALING|[7:3] amp mod sense [2:0] kbd rate scaling|patch|Operator keyboard rate scaling and amplitude modulation sensitivity|
|0xF0|1|-|P_EGS_AMP_MOD|[7:0] value||Master amplitude modulation|
|0xF1|1|-|P_EGS_KEY_EVENT|[5:2] voice # [1] key on [0] key off| |Voice event shift register|
|0xF2|2|-|P_EGS_PITCH_MOD|[15:4]|-2400 to 2399 cents|Master pitch modulation|

**NOTE:**

1. 2 byte registers are big endian
2. When P_EGS_OP_PITCH is a ratio (bit 0 is 0) then the 15-bit pitch encoded is `0x800 * log2(ratio) + (0x232C >> 1)`
3. When P_EGS_OP_PITCH is fixed (bit 0 is 1) then the 15-bit pitch encoded is `0x800 * log2(freq) + (0x16AC >> 1)`

## Block Diagram

The following diagram is based on the diagram in the DX7 service manual, but with a bit more detail based on the DX7 firmware disassembly, some guesses on my part and using the symbol names AJXS used in his disassembly.

![Block diagram](https://github.com/AnotherJohnH/picoX7/blob/main/docs/Research/YM21290%20EGS.png)

This diagram leaves me with some questions...

1. Should addition of P_EGS_PITCH_MOD be gated on the operator ratio/fixed bit too? - A. Seems not
2. Why have P_EGS_OP_DETUNE when the value could have been added by the firmware to the freq ratio?
3. Is P_EGS_OP_FREQ Q4.11 (my guess) or Q4.10 (the AJXS disassembly comments)? - A. Q4.10 now seems right
4. Won't adding P_EG_OP_LEVELS before the envelope generator impact the speed of the envelope?
5. The 6303 timer OC value set by the firmware would hint at 375 Hz firmware update rate. However there will be an interrupt latency (12 cycles?) and the handler executes several instructions before reseting the timer counter (13 cycles?), so the actual update rate is going to be less (372.29 Hz?) see * in the diagram above
6. The update frequency 4,713,216 Hz was derived from the oft quoted DX7 sample rate of 49,096 Hz (e.g. x 16 x 6). Seems very unlikely that the master crystal would have such an odd frequency of 9,426,432 Hz. AJXS has posted a newly discovered [technical reference](https://archive.org/details/yamaha-dx-7-technical-analysis). Which states that the master clock was 4,713,250 Hz. So the DX7 sample rate was probably a fraction higher than 49,096 Hz.

## Information sources
* The DX7 ROM disassembly by AJXS
* The DX7 service manual
