This workshop is about:
 - creating data collection nodes
 - saving different types of information
 - txt vs json formats
 - annotations

# Preliminaries

First, synchronise your fork with the main repository on GitHub (`Sync fork`) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, source the repository `source install/setup.bash` and then, in a new terminal run the simulator (or a real robot). Test all the developed functionality from Workshop 2. For example, to run the detector node, in a new terminal source the repository again and then run `ros2 run rob2002_tutorial detect_basic.py`. 


## Launch files

Instead of running each node every time you work on your project, you can set up a launch file automatically starting all specified nodes. An example launch file [detect_count.launch.py](https://github.com/gcielniak/ROB2002/blob/main/src/rob2002_tutorial/launch/detect_count.launch.py) is included in the `rob2002_tutorial` repository demonstrating how to start both the detection and counting nodes. First, incorporate that launch file into your project, keeping in mind that some changes are required to the `setup.py` file ([lines 2-3](https://github.com/gcielniak/ROB2002/blob/main/src/rob2002_tutorial/setup.py#L2-L3) and [line 15](https://github.com/gcielniak/ROB2002/blob/main/src/rob2002_tutorial/setup.py#L15) need to be copied over). Once you test that everything runs as required (`ros2 launch rob2002_project detect_count.launch.py`), modify the launch file such it also starts the movement node. 

## Basic data logging

The easiest way to log ROS topics to a text file is through a Unix [standard output redirection](https://learning.lpi.org/en/learning-materials/010-160/3/3.2/3.2_01/). For example, to log the output topic from the detector (`/object_polygon`), issue a ROS topic inspection command `ros2 topic echo /object_polygon` and add the following redirection to the end of the command ` > detector_log.txt`. Leave it running for a while and then inspect the content of the 'my_log.txt'. This way, you can log not only every possible ROS topic but also any output from the node being printed to the terminal. Try it out for example with the console output of the counting node `ros2 run rob2002_tutorial count_basic.py > counter_log.txt`. This general approach is typically useful if a very quick solution for data logging is required. In general, such logs would require writing specialised reading parsers so that this information can be then easily read and processed.

One simple solution to store ROS topic data in a format suitable for further analysis is to change the output format to tabular CVS format which can there be easily imported into Python. Let's take our previous example to illustrate the principle. Run the `ros2 topic echo --csv /odom > odom_log.csv`. Check out the resulting file and discuss how to import such data into Python for further processing.

Run one of the mover behaviours and collect the information about the odometry topic. Let's also separate our evaluation files and data from ROS packages. Log the odometry data using the following command: `ros2 topic echo --csv /odom > evaluation/data/odom_log.csv`. Inspect the files and note where it is located and which columns correspond to x,y coordinates of the robot position. Then run the data visualisation script that demonstrates a simple reading of tabular data and visualising the recorded odometry message (x, y coordinates).

## Image data

For image data, it is desirable to store camera and processed images in an image format rather than rows of data. 

## Additional considerations:
 - Launch file (for real and simulated robot), introduce a node parameter
 - Creating own simulated worlds in Gazebo
