Week of 1/7:

Monday, I continued work on the code I was creating for the motor. I created a while loop that would try moving the motor counterclockwise until the sensor was triggered by the nail, then it would pause the motor for two seconds and move 600 'steps' clockwise. Because I entered this code into a while loop, I expected it to keep repeating the process. I found that it would work correctly once, then not correctly execute the line of code to move the motor 600 steps clockwise. 

Friday, I realized that I needed a way to end the loop that was more efficient than just running a new script and ending it. I added a keyboard interrupt line that would break the while loop by hitting Ctrl+C while the code was running. I tried fixing the problem I was having with the code inside of the loop, but I did not solve it. Below is a photo of the code for the Tippy Maze motor that I had by the end of the week.

[[images18//tippycode.png]]