### 14th July 2023
Re-worked the MIDI SysEx implementation in [Source/DX7/Synth.h](https://github.com/AnotherJohnH/picoX7/blob/main/Source/DX7/Synth.h) so that single patch dumps can be received from voice editors like Dexed. In theory a full bank of 32-patches, and individual parameter edits could also be received, but that has not been tested. 

Despite owning a USB to MIDI out adapter seem unable to get MIDI out from my Mac book working. So hacked Dexed to spool single patches directly to the Pico over the serial port used for debug; which on the RX side, despite being the wrong baud rate, has been connected up as an extra MIDI-in. The MIDI interfaces on the Pico rely on the UARTs being polled regularly. They do not have a huge FIFO coupled with the lower 9600 default baud rate on the debug UART was leading to garbled SysEx messages, i.e. data loss, at the Pico end. Changing the send of the SysEx to write() no more than 8 bytes at a time with usleep()s in-between solved the problem.

Quick and dirty patch to change STORE button on dexed to SEND (to picoX7). Warning, untidy and contains hard-coded paths: 
[dexed.patch](https://github.com/AnotherJohnH/picoX7/files/12053027/dexed.patch)
