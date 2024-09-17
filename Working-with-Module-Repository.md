This repository is a good starting point for your code development in this module. It contains a basic setup enabling easy integration with either real or simulated robots through ROS2 and containerisation. It provides a preconfigured [Development Container](https://containers.dev/) with ROS2 installed and a VNC-based light Desktop integrated enabling interaction through the browser. Most of the instructions in this repository are only tested in the computing labs but you should be able to replicate this setup on your computer at home and continue development from any place.

## Pre-requisites

First, switch the lab computer on and select an operating system. We recommend Ubuntu Linux-based Pop!_OS but Windows is also fine. You will also need your GitHub account if you do not have one yet. The containerisation is realised through Docker, and for code development and interaction with the robots, we will use Visual Studio Code (VSC). Both Docker and VSC are already installed in the labs and available through the taskbar/dock. On Windows machines, you may need to start the Docker Desktop manually.

In GitHub, fork the [LCAS/ROB2002](https://github.com/LCAS/ROB2002) repository to your own GitHub account by clicking on the fork button (top right of the header). Then clone that repository to your local computer by using VCS: from Explorer, click on Clone Repository and provide the URL to your repository (e.g. https://github.com/your_github_username/ROB2002). Then select the repository destination folder (e.g. Documents) and if prompted, open the repository in VSC and approve the trust option. The local folder structure should be the same as the GitHub repository.

## Development Environment

Re-open the repository in the container. The first time it happens, this will take some time (minutes), but eventually the build script will open automatically the browser window with the embedded lite Desktop (no-VNC). Click on connect click on "Connect" and enter the password `vscode` when prompted.

Now you can try to start the simulation or real robot.
