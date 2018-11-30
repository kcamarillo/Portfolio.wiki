Week of 11/5

This week, I continued with the coin reader. After all of the trouble we went through trying to read the outputs from the parallel port, Mr. Harlow and I decided to try to read data coming from the serial port on the coin reader. We had the coin reader hooked up to 5 volts and ground via the Arduino power plank. We hooked up the signal wire to a device which allowed us to connect via USB to the tablet. 

On the tablet, Mr. Harlow downloaded RealTerm. RealTern is a terminal which could display the readings we were getting from the serial port on the coin reader. We set the terminal to 1 bit for stopping bits, uni8 for display, and no parity. With these settings, we were able to read the data. When I would insert a quarter, 25 would appear on the terminal screen. We were very happy about being able to read the signals, but we were ready for the next challenge.

My next task was to figure out how to read the data through a Raspberry Pi. I began watching videos on Thursday to get ideas on how to do this.