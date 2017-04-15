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
- #### RANDOM MOVE
The random motion which forms the basis of our mapping algorithm is carried out in this state. As soon as the mapping state machine comes active, this is the default state it goes to. In this state, the robot does a pseudo-random walk, based on the laserscan data obtained from the LIDAR. If an obstacle is detected, the robot rotates till its path is clear, and then moves forward. The LIDAR data is also used to get a basic knowledge of the surroundings, to distinguish between empty corridors/open spaces and walled spaces, so that the robot can traverse these open spaces faster, thus reducing mapping time. A kill and stop switch is also built into the state, the kill switch terminates mapping, and the stop switch stops movement for as long as it is pressed. This state also checks how close the robot is to an ALVAR tag, and if it is close enough, then it moves to the next state.

- #### GET WAYPOINT
Here the robot detects the ALVAR tag. positions itself close to it, reads the tag content, and saves the robot's location along with the alvar tag data that was read.

- #### CHECK WAYPOINT
This state checks if the ALVAR tag the robot is looking at is not referencing a way point/location that has already been saved before. If this check is passed, the new way point is saved, and if it is not, then, the waypoint is discarded. Also, this state turns the robot around by 180 degrees (so that it'll not detect the same way point immediately again).

- #### TERMINATE MAPPING
This state terminates the mapping state machine. It launches the patrolling state machine, passes the final location of the robot, and the map data, to the AMCL node, saves the desired way points into a .YAML file,  and starts the patrolling state machine.

### PATROLLING
- #### PROWL
- #### CLICK PICTURE
- #### DETECT EGGS
- #### TERMINATE PATROLLING
## Challenges
## Execution Instructions
## Conclusion
