## Overview
The OAK Architecture's hind-brain is built upon the Arduino Teensie 3.5, which uses a different Arduino environment than the usual Arduino development boards. The following is a guide to setting up the environment for writing code to Teensies and use Rosserial with them.

## Setting up Rosserial
*Note: This process is necessary because Rosserial on Indigo has not been updated to allow class members to be callbacks for subscribers. A pull request has been submitted to fix the problem, and these commands may be deprecated in the future.*
1. Clone [olinrobotics/rosserial](https://github.com/olinrobotics/rosserial) into your catkin workspace source directory: `git clone https://github.com/olinrobotics/rosserial.git`
2. Remove your current version of rosserial, if you have it: `sudo apt-get remove ros-indigo-rosserial`
3. checkout the indigo devel branch within the rosserial directory that you just cloned. `git checkout indigo-devel`
4. catkin_make in your catkin workspace: `catkin_make`
