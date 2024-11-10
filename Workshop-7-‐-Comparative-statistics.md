## Preliminaries

First, synchronise your fork with the main repository on GitHub (`Sync fork`) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the repository `source install/setup.bash`. 

## Comparative statistics

The evaluation folder contains a [comp_stats.py](https://github.com/LCAS/ROB2002/blob/main/evaluation/comp_stats.py) file illustrating the use of different statistics covered in the mini-lecture. The script features two data sets A, B with numbers generated from a normal distribution (normally these would be your experiential results, e.g. object counts from individual experiments). Inspect the file and check how the key metrics are being implemented including standard error, one- and two-sample t-tests and how to obtain p-values.

1. Interpret the results using the p-values and decide if the results of the tests confirm or reject the alignment (null hypothesis). Discuss the results with your peers.

1. Experiment with different values of N and N_short (e.g. 40 and 10, 100 and 20) to see how the results and metrics change paying attention especially to p and t values.

1. Consider, how to use these tests for the assignment.


