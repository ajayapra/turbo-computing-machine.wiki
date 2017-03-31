# Project: Egg Hunter MK1
## Problem Statement
To make a Clearpath Jackal UGV the greatest easter egg hunter of all time!
## Summary
The Easter Egg Hunt challenge is divided into the following sequential steps, each of which have to completed successfully to do well in the next section.
- The Jackals will be turned on and left to explore the room in which the challenge takes place
- There will be Easter bunnies holding Alvar markers spread across various locations of the room, which the jackal has to find by exploring.
- Save the rabbit locations as way-points and finish exploring the room when ? number of distinct bunnies has been tracked.
- Terminate random motion after going back to the first bunny, and start patrolling between the "bunny" waypoints
- Once a waypoint is reached, count the number of eggs in the easter bunny basket
- Keep counting eggs by color until the last bunny has been reached
- Terminate by providing a display of the number of eggs detected per color, and the final location of the robot WRT to the Alvar Tag.

From this task description it is clear that we have two distinct sets of goals to be met here. 
- **Navigational goals**: Create a psuedo-random walk process that will save locations of the Easter bunnies as they're detected, and then navigate to the first bunny it saw, save the map, pass its location (the first Easter bunny) to the localization algorithm, and terminate. Then start patrolling between waypoints.
- **Image Processing goals**: Create a pattern recognition program to detect an Alvar Tag, and to save a location when an Alvar tag is detected. Also create a shape recognition program to isolate and count easter eggs from the background data.
- **Integration Goals**: Define distinct states for each action the robot has to follow based on the data it recieves, and thus create a state machine that implements the decision tree to be followed by the robot.
## System Description and Algorithm
Given below is the high level flowchart of the algorithm being used to solve this problem.

![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/flowchart.PNG?raw=true)
## Challenges
## Execution Instructions
## Conclusion
