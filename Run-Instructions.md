## Run Instructions
Run the following instruction in the same order.
```
roslaunch pedsim_simulator Training.launch gui:=false
roslaunch ramp_launch turtlebot.launch
roslaunch ramp_launch planner_full_costmap_simulation.launch
```