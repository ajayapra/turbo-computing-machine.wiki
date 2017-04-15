# Project: Egg Hunter MK1
## Problem Statement
To make a Clearpath Jackal UGV the greatest easter egg hunter of all time!
## Summary
The Easter Egg Hunt challenge is divided into the following sequential steps, each of which have to completed successfully to do well in the next section.
- The Jackals will be turned on and left to explore the room in which the challenge takes place
- There will be Easter bunnies holding Alvar markers spread across various locations of the room, which the jackal has to find by exploring.
- Save the rabbit locations as way-points and finish exploring the room when ? number of distinct bunnies has been tracked.
- Terminate random motion after going back to the first bunny, and start patrolling between the "bunny" way points
- Once a way point is reached, count the number of eggs in the Easter bunny basket
- Keep counting eggs by color until the last bunny has been reached
- Terminate by providing a display of the number of eggs detected per color, and the final location of the robot WRT to the ALVAR Tag.

From this task description it is clear that we have three distinct sets of goals to be met here. 
- **Navigational goals**: Create a pseudo-random walk process that will save locations of the Easter bunnies as they're detected, and then navigate to the first bunny it saw, save the map, pass its location (the first Easter bunny) to the localization algorithm, and terminate. Then start patrolling between way points.
- **Image Processing goals**: Create a pattern recognition program to detect an ALVAR Tag, and to save a location when an ALVAR tag is detected. Also create a shape recognition program to isolate and count Easter eggs from the background data.
- **Integration Goals**: Define distinct states for each action the robot has to follow based on the data it receives, and thus create a state machine that implements the decision tree to be followed by the robot.
## System Description and Algorithm
Given below is the high level flowchart of the algorithm being used to solve this problem.

![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/flowchart.PNG?raw=true)

At the core of the egg hunting robot, is a state machine, with two distinct states, one for mapping and finding the locations of the Easter bunnies by tracking ALVAR tags, and another for patrolling the map, using the bunnies for way-points, and counting the eggs, returning a final egg count, classified by color, in the end. 
 
### Mapping
The goal of the mapping state is to map the area, and get the locations of the Easter bunnies with respect to the map. To achieve this task, the mapping state carries out the following functions.
- Carry out a random walk, while avoiding obstacles, and collisions
- Once an Easter bunny is seen, save its location to be used in the future for navigation
- An emergency stop button needs to be implemented to halt the experiment, in case something goes wrong.
These functions are then mapped to the following states inside the mapping state machine
#### RANDOM_MOVE
## Challenges
## Execution Instructions
## Conclusion
