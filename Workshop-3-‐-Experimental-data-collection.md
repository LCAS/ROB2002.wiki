This workshop is about:
 - creating data collection nodes
 - saving different types of information
 - txt vs json formats
 - annotations

# Preliminaries

First, synchronise your fork with the main repository on GitHub (`Sync fork`) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC.



## Launch files

Instead of running each node every time you work on your project, you can set up a launch file automatically starting all specified nodes. An example launch file [detect_count.launch.py](https://github.com/gcielniak/ROB2002/blob/main/src/rob2002_tutorial/launch/detect_count.launch.py) is included in the `rob2002_tutorial` repository demonstrating how to start both the detection and counting nodes. First, incorporate that launch file into your project, keeping in mind that some changes are required to the `setup.py` file ([lines 2-3](https://github.com/gcielniak/ROB2002/blob/main/src/rob2002_tutorial/setup.py#L2-L3) and [line 15](https://github.com/gcielniak/ROB2002/blob/main/src/rob2002_tutorial/setup.py#L15) need to be copied over). Once you test that everything runs as required (`ros2 launch rob2002_project detect_count.launch.py`), modify the launch file such it also starts the movement node. 

## Additional considerations:
 - Launch file (for real and simulated robot), introduce a node parameter
 - Creating own simulated worlds in Gazebo
