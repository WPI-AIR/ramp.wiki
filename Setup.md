## PedSim Setup
```
# delete any previous build
rm -r catkin_ws/build_isolated
rm -r catkin_ws/devel_isolated
cd catkin_ws/src/ramp/pedsim_ros
git submodule update --init --recursive
cd ../..
catkin_make_isolated
```

## Keras RL setup
Keral-Rl git repository: https://github.com/keras-rl/keras-rl
```
cd keras_rl
python setup.py install
```
Now you can import Keras-RL lib via `import rl`

## Gazebo8 Installation with ROS Kinetic
Follow instructions here: http://gazebosim.org/tutorials?cat=install&tut=install_ubuntu&ver=8.0  

Download Dependency packages:
```
cd catkin_ws/src/
git clone https://github.com/ros-controls/control_toolbox
git clone https://github.com/ros-simulation/gazebo_ros_pkgs
git clone https://github.com/ros-planning/moveit_msgs
git clone https://github.com/wg-perception/object_recognition_msgs
git clone https://github.com/OctoMap/octomap_msgs
git clone https://github.com/ros-controls/realtime_tools
git clone https://github.com/turtlebot/turtlebot_simulator
cd ..
catkin_make_isolated
sudo apt-get install ros-kinetic-controller-manager
sudo apt-get install ros-kinetic-transmission-interface
sudo apt-get install ros-kinetic-joint-limits-interface
```
Note: The git clone downloads the package from the default branch. Run `git checkout <kinetic_branch_name>` before `catkin_make_isolated`. 