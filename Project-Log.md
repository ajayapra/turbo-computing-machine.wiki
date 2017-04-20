# [Project Design Document](https://docs.google.com/a/mtu.edu/document/d/1Y0g1HWkDrIogvq97kisiPD0x5u95GusBKP44c_I_bgc/edit?usp=sharing)
# Week 1 (3/26)
### Tasks
- Aswin: Finish SMACH tutorials and implement a state machine that switches surface level dummy states and sets rosparams. Make a flowchart showcasing the decision tree to be followed by the bot to make choices based on external inputs. Update Wiki to include more detail about initial solution approach. Maintain the design document.
- Prithvi: Create image recognition programs for shape detection (egg) and alvar pattern detection (Check this out: http://wiki.ros.org/ar_track_alvar). Take a set of 5 unique Alvar codes that will be used by the node to compare the code that it sees against, and then publish the central pixel location, which can then be used to position the robot. For the eggs, detect shape, then detect color shade as a subset of 7 colors, and use it to increment a counter. Use the picture on Canvas for the project description to test this.
- Roger: Modify existing random movement code to include coordinate save on key-press, and to terminate movement, exit clean, and save the map on another keypress. Keep track of topic names you use, so that we can swap out the same topic for the joystick in the end. (TIP: Leverage and tune the random walk code designed by Ian's team for Project 5, since I think it also involves a level of velocity scaling depending on the openness of the space it encounters)

NOTE: Update all topic, rosparam, and message names you use in the design document, with a brief writeup of what it contains and what it is being used for. 

### Results
- Flowchart has been made. Project plan to be updated soon with the states and the description in the new flowchart. Initial image processing and movement algorithms developed. SMACH tutorials have been done. Also, initial mapping and navigational algorithms were developed

# Week 2 (4/2)
- Tasks from week 1 spilled on to Week 2. Due to exams and other commitments, the team couldn't meet for a week. However progress was being made on modifying the egg detection and movement algorithms to work with each other.
 
# Week 3 (4/9)
- Debugging issues from Week 2, and getting something to work on the Jackal. Other subjects piled up exams and projects this week, so, we could not dedicate as much time as we liked on this project.  

### Results
- Major breakthorugh in getting the full navigational stack to work in Gazebo.
- Alvar tag detection is buggy on the jackal, mostly owing to missing packages
- SMACH implementation remains
 
# Week 4 (4/16)
- Convert all code into final SMACH by Friday. Test the algorithm on Saturday and sunday, to tune and iron out bugs. Hopefully, get to final build state by monday.

### Results
- Navigation works flawlessly. Visualization of waypoint save and navigation (for debug purposes) carried out using Rviz
- Egg Detection works fine.
- Started work on ALVAR, hopefully it'll be finished and integrated by Friday night.
### Challenges
- Getting a waypoint out in realtime while navigating.
- Detecting eggs only, and not bunny feet.
- Getting ALVAR to work on the Jackal