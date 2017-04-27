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

![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/flowchart_final.png?raw=true)

At the core of the egg hunting robot, is a state machine, with two distinct states, one for mapping and finding the locations of the Easter bunnies by tracking ALVAR tags, and another for patrolling the map, using the bunnies for way-points, and counting the eggs, returning a final egg count, classified by color, in the end. 
 
### MAPPING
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
This state machine is called by the Mapping state machine in its termination sequence. The input data to this state machine includes the rosparam where we saved the waypoints obtained from the first mapping run, and the map itself. 
- #### PROWL
In this state the saved waypoints rosparam is read, and converted to MoveBaseGoals. As a goal is set, it is pushed off the top of the waypoint stack. The MoveBaseGoal is set, and the MoveBaseActionClient is initialized to start moving towards the waypoint, Once the waypoint is reached, states are switched. This state also includes an emergency start/stop button, to stop/resume patrolling if required. 
- #### GET ALVAR
This state is the default state for the patrolling state machine. The Get Alvar state initially looks for an Alvar tag at the starting point to acquire its associated number to navigate to the easter bunny with the same alvar number that it detected in the mapping state. to cunt its eggs. Once the waypoint is reached, the robot will find itself facing the bunny, since the goal pose is designed in this way from the mapping state machine. The robot then takes a picture of the bunny with the basket of eggs and moves on to the next state. 
- #### DETECT EGGS
Once the Jackal reaches the target waypoint to count the eggs in the basket, it performs a routine to inch closer towards the bunny while being mindful of its obstacles. The detect eggs state involves an image processing algorithm that parses the image, and detects the number of eggs in the bunny's basket. A running counter keeps track of the number of colored Easter eggs encountered, and counts them by color. Once the counting is done, the state switches back to the starting waypoint through the PROWL state.
- #### TERMINATE PATROLLING
Cleanly exits all thhe node once the target waypoint is covered, or the emergency stop button is encountered. Shows a count of all eggs by color, and the present location of the robot, which is defined by the alvar tag held by the bunny closest to the robot.

### Topics used
- *action_input* - General topic that handles all human input (keyboard/bluetooth controller) to the robot. Can be used to start nodes, switch from mapping to patrolling, and to halt robot motion while mapping. 

### Params used
- */navigation/waypoints* - Used to store bunny locations as waypoints as they're uncovered in the map.

## Implementation
We have implemented our state machine for achieving these tasks as two python files, with two separate state machines in them. 
- **mapping.py**
- **patrolling.py**

Thus on launch, we bring up the following nodes in our launch file
- **gmapping** - Tuned by editing launch file params to provide reliable mapping
- **sick-lms-wrapper** - For LiDAR input
- **usb-cam** - For camera input
- **mapping.py** - Launches the **MAPPING** state machine
- **keyboard_pub.py** - (Optional) Keyboard input for debugging
- **bluetooth_pub.py** - Converts the bluetooth controller inputs into keystrokes for publishing to *action_input*
- **alvar.launch** - To enable alvar tag detection
- **alvar_pub.py** - Converts alvar inputs into keystrokes, and publishes the alvar number to a separate topic, which will be subscribed to in *GET_WAYPOINT* to save the alvar number.

On reaching the *TERMINATE_MAPPING* state of the mapping state machine, we launch the following nodes before killing the mapping state machine/node

- **map_saver** - Saves the map obtained from the last run of mapping, to be passed to the map_server node of amcl
- **patrolling.py** - Launches the **PATROLLING** state machine
- **amcl** - Uses a launch file to pass the last saved map to the node. The final position of the robot is passed as the initial position argument to the launch file.  
- **move_base** - Used for path planning while navigating

## Challenges
We faced a lot of challenges during the course of this project, some of the prominent ones were:
- **URDF Issues**: We had a lot of trouble getting our URDF implementations (sourced from project 5) for the LiDAR to work on the Jackal. After a lot of failed testing, we decided to start from scratch and implemented a ful blown XACRO implementation of our LiDAR model. This XACRO generates a URDF which loads our configuration into the /robot_state_publisher every time it is invoked via launch file, thus avoiding debilitating kernel crash issues that are caused by badly formed URDFs
- **/use_sim_time**: Possibly the biggest challenge we ever faced in implementing this project, and one that took two days of debugging to figure out, the */use_sim_time* param was set in our Jackal, for reasons unknown to us. We tried tracking it down to the launch file that set the param, but that search proved unsuccessful. The */use_sim_time* param forces rospy to use simulated time, which, since it does not exist while running programs realtime on the jackal, then causes all rospy.Rate.sleep() to block execution without throwing an error or a traceback. The absence of a traceback or program termination made us suspect that our node was not working as it should be, but no amount of debugging could fix it, until we realized what the true issue was
- **Camera Calibration issues**: We had issues performing the camera calibration routine, which was required for the ALVAR library to start tracking ALVAR tags. Since the ALVAR detection algorithms have inconsistent tracking to begin with, we doubted if it was incorrect calibration that was causing the Jackal to not track ALVAR tags. It took us a lot of tries to get the calibration just right and running.
- **Bad localization filters**: The navigation nodes suffered from a variety of issues due to bad localization filters, which usually place the jackal at a point in space above or below the z plane where it is supposed to be at.

## Execution Instructions
To run the project, source the repository on the jackal, delete the build and devel folders in catkin_ws and run a catkin_make. Once that is done, run

    roslaunch test_build final.launch

to launch the mapping node. The mapping node will terminate into patrolling automatically once the 3 bunnies are found, and the robot has seen the home alvar tag. As of now, this functionality needs a bit of debugging, but we'll be fixing it soon. The mapping node works flawlessly, which demonstrates the bunny tracking functionality, estimating and caching the pose of the robot as it first sees the bunny.

To view the robot creating waypoints in rviz, after running *final.launch*, source the remote_jackal.sh script on the local machine, and then run

    roslaunch test_build rviz_custom.launch

## Results
- **Calibration**
The cal.yml file which is used for calibrating the PS3 camera is obtained by using the camera_calibration_parsers package. The calibration is done by connecting the PS3 camera to the laptop and using the camera_calibration package. The results shown in the image below are converted to the .yml file.
![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/calibration.png?raw=true)

- **Waypoints and Mapping**
Below is one of the output maps of the given arena in the final competition. The blue arrows represent the orientation the jackal was in when it detected the ALVAR markers on the bunnies. The points where the arrows are thrown are the waypoints of the jackal. The jackal, after finding all the bunnies, comes back to the starting point and searches for the given tag in the arena using these waypoints and markers. The larger circles represent the drums in the arena. The smaller circles (sort of) represent the bunnies, as they were placed on cylindrical buckets. 
![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/Screenshot%20from%202017-04-26%2017:03:17.png?raw=true)

- **Egg counting**
The egg counting works pretty well. It does not detect just one egg among all the ones present in three different locations. This is due to the lighting conditions. The terminal shows the number of eggs present in the basket.
- Bunny ONE
![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/result1.png?raw=true)
- Bunny TWO
![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/result2.png?raw=true)
- Bunny THREE
![Flowchart](https://github.com/ajayapra/turbo-computing-machine/blob/master/result3.png?raw=true)
