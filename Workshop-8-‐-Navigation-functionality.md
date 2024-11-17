## Preliminaries

First, synchronise your fork with the main repository on GitHub (`Sync fork`) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the repository `source install/setup.bash`. 

## Task 1 - Map-based navigation

For this task, you should work in simulation for the time being.

1. First, launch the simulation `ros2 launch limo_gazebosim limo_gazebo_diff.launch.py`.

1. Launch the navigation stack by invoking the following command `ros2 launch limo_navigation limo_navigation.launch.py`. You should see the rviz visualisation of the robot, its sensors and the map of the environment.

1. Send the robot a goal by using the 2D Goal Pose button in the top bar in Rviz. A green arrow will appear at the point where you click on your mouse, and releasing the click the new goal will be sent to the robot. Note the behaviour of the robot in this autonomous mode. Try out different locations and note any problematic situations.

## Task 2 - Planners
The navigation system uses two planners to direct the robot to the desired goal. The global planner devises an obstacle-free route to the goal using the entire metric map whilst the local planner plans the safe route in the local vicinity of the robot and keeps the robot away from obstacles. 

1. In Rviz add visualisations for local and global paths: rviz option `Add/By topic/` and then `/plan/Path` and `/local_plan/Path`. Change the colours so you can differentiate between both paths. 

1. Inspect how the global and local paths differ, while the robot is approaching the destination point.

1. Now, add some obstacles to the Gazebo environment and note the behaviour of both planners in presence of objects not originally present in the map.

