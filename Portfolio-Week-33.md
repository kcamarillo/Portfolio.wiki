Week of 4/29:

Monday, I worked with Mr. Harlow to determine the best spots for the limit switches I would be using for homing the axes of the maze. We taped the sensors to different spots to see where they would not disturb the maze functionality, but still be in a spot where I could make use of them. We decided that next to the motors that move the x and y axis would be best. Mr. Harlow helped me find the wood screws that would fit in the holes of the piece that fixes the limit switch in position. I then drilled holes for the screws and put the limit switches in place. Below is a photo of one of the limit switches in place on the underside of the maze.

[[images33/limitswitch.jpg]]

Tuesday and Wednesday, I worked on the homing feature of the maze using the limit switches. I used the goUntilPress function on the stepper, which worked fine. At first I was having trouble because after the motor triggered the limit switch, it would not move. Mr. Harlow advised me that after I used the limit switch with the motor, I would have to get the status of the motor so that it would begin functioning like normal. Below is a photo of the homing code as it was in progress.

[[images33/homing code.png]]

Friday, I began working on the gumball release motor. I knew that this moto would only work in one direction, which was the opposite direction that the motor usually works in. From my previous work with the transmission for the gumball release, I knew that microsteps had to be set to 32, the transmission ratio was set at 77, revolutions per minute would be around 200, and the current used should be about 50 Amps. I couldn't get it to work, so Mr. Harlow took a look at it. He concluded that he would have to set different settings for this motor because it was different from the typical stepper motor. He told me that he would look at two of my classmates' code because they had a similar motor to the one I was using.