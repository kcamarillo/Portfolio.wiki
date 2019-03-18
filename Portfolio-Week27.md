Week of 3/11

Monday, I worked with a mentor to get the joystick working with the single motor. When the joystick would move right, the motor would turn clockwise, and when the joystick moved left, the motor would turn counterclockwise. The motor would continuously turn, which was something that I knew I would need to limit to only 60 steps in either direction,  in accordance with the movement of the joystick. Ms. Woods gave me a gumball release machine to program near the end of the day. I extended the wires for the motor that controlled the transmision to turn the gears and release the gumball.  Below is a photo of the motor, transmission and gumball release device.

[[images27/transmission.jpg]]

Tuesday, I worked on trying to develop code for the gumball release device. My mentor believed that we did not have enough current running through the motor, so he advised me to increase the current going through the motor to 200 amps. This amount of amps ended up burning the port on the slush engine board. Before we replaced the board and tried using the motor again, we tested the device using Mr. Harlow's power plank. A photo of the device attached to the power plank is below. While using Mr. Harlow's power plank, he suggested turning the direction of the rotation to counterclockwise, because the gears inside of the gumball release device looked like they only worked in one direction. After doing this, we found that it worked, but it was really slow. I was able to show Alexa, one of my classmates who designed the Tippy Maze, and she was really excited. Seeing her excited got me excited for the final product as well!

[[images27/power plank.jpg]]

Wednesday, I had to move the motor I was using to a different port, because port 0 was burned. After trying to run the code, I found that it was still not working. I replaced the slush engine, but I was still getting an error that said 
"Check SPI configuration and cables". After talking to Mr. Harlow about the situation, he was convinced that the Raspberry Pi had also burned out when the port burned out on the SLush Engine. He gave me another Pi and I replaced it, then the set up began working again. After doing this, I decided to add the second motor to control the Y axis. I now had two motors initialized in the code; "mx" which was the motor controlling the x axis, and "my" which was the motor controlling the Y axis.

Thursday, -made max steps 60, which would allow the motor to move only 60 steps, -started using coin aceptor module in code with Tippy Maze. -trying to figure out which functions I need where.

Friday, -continued working on code by myself