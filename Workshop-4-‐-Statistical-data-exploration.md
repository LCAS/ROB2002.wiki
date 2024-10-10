## Preliminaries

First, synchronise your fork with the main repository on GitHub (`Sync fork`) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the repository `source install/setup.bash`. 

## Statistical summaries

This task does not involve the robots directly but rather a statistical analysis of the experimental data recorded in a file. The provided example data file `evaluation\ref_data\head_size_gt.csv` contains manually collected measurements of broccoli head sizes used in developing vision systems for robotic harvesters. In addition, the [evaluation\numpy_stats.py](https://github.com/LCAS/ROB2002/blob/main/evaluation/numpy_stats.py) script demonstrates how to read the files and calculate various statistics which summarise that data. To run the script, type `python3 evaluation\numpy_stats.py` and you should see the summary statistics printed out in the terminal and a plot window with the histogram in the novcn browser window. 