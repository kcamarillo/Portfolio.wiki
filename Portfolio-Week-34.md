Week of 5/6

Tuesday, I worked on the candy release motor with Mr. Harlow. He found a spreadsheet that contained the information on how to set up the motor in Python so that it runs properly. I used this in a python shell to verify that it worked, and after some tweaking, the candy release motor was working properly. It took a lot of fine tuning to get all the settings right in relation to the needs of the candy release mechanism. The motor is quite slow so it takes a long time for one jawbreaker to be released.

Thursday, I transferred the code to its own python file and began to try for the magic number that would allow one jawbreaker per cycle to be released. I then started having some problems with the code because of the function (#m.setSlope(0x08BB, 0x02A, 0x06F, 0x06F)) so I decided to comment it out and see if the code would work. Thankfully this was not a vital function in the code so it ran without this function.

Friday, I continued messing around with the candy release motor code to find a number that would work. After a long process of just watching the number of cycles vs number of jawbreakers released, I found that 77 worked the best. I think that the reason behind this is because of the ratio between the transmission and the motor is 77.1:1. Below is a photo of the transmission in the project.

[[images34//transmission.jpg]]