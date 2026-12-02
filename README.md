# DS2 Library
*	Made to simplyfy the communication between arduino code and ECUs using DS2 k-line protocol ISO 9141.
	It was made and tested for L9637D but any interface should work the same way. 

*	Look at [example](examples/BasicExample/BasicExample.ino) and drop ['libraries'](libraries) folder into your library location.

*	More info about the project on [RomRaider Forum](https://www.romraider.com/forum/viewtopic.php?f=58&t=17030) <==
*	and [MS4X.net wiki](https://www.ms4x.net/index.php?title=Logger.S) <==


## Protocol DS2
*	Echo - if you send any command on DS2 it responds with whatever was send due to way K-line is like constructed.
*	Imagine K-line being a single guitar string and our TX is making it vibrate and our RX is constantly picking up this vibrations. This is echo
	
*	1st byte in command/response is device which should receive command or which send the command
	0x12 - ECU default

*	2nd byte is command/response length

*	3rd byte for response it's acknowledge byte A0 meaning positive response, B0 being negative and any other (usually FF) being error; for command is specific to command itself.
	
*	4th - Xth bytes are for payload

*	Last byte is always XOR checksum. You can use this calculator to get it: https://www.scadacore.com/tools/programming-calculators/online-checksum-calculator/

*	Some commands for DS2 for BMW including MS41 / MS41.1 / MS41.2 / MS41.3 / MS42 / MS43:
	-	ECU id - {0x12, 0x04, 0x00, 0x16}
	-	General values - {0x12, 0x05, 0x0B, 0x03, 0x1F}
	

## Protocol KWP2000 (K-line)
*	`setKwp(true)` - BMW KWP2000* (ME7.2, ME9.2, MSV70, DDE): {0xB8, target, source, length, payload..., XOR checksum}
*	`setKwp(true, true)` - ISO 14230 KWP2000 (e.g. BMW Motorrad BMS-K): {0x80 | length, target, source, payload..., checksum}
	or {0x80, target, source, length, payload..., checksum} for payloads over 63 bytes. The checksum is the sum of all previous bytes modulo 256.
	Wake the ECU with StartCommunication {0x81, 0x12, 0xF1, 0x81, 0x05}. The UART must run 8N1 (usually 10400 baud), not DS2's 8E1.
*	In both KWP modes `getByte`/`getInt`/`getUint64` offsets start at the service id byte of the response (`getPayloadOffset(data)`).

> #### Copyright 2020 - Made by sorek.uk

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software
> and associated documentation files (the "Software"), to deal in the Software without restriction,
> including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense,
> and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so,
> subject to the following conditions:

> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
> WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
