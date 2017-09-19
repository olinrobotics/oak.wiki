## Overview
The OAK Architecture's hind-brain is built upon the Arduino Teensie 3.5, which uses a different Arduino environment than the usual Arduino development boards. The following is a guide to setting up the environment for writing code to Teensies and use Rosserial with them.

## Setting up Arduino IDE
1. Download Linux version of the [Arduino IDE](https://www.arduino.cc/en/main/software)
2. Extract arduino folder to the downloads folder, then move it to /opt: 
```
cd Downloads/
sudo mv arduino-#.#.# /opt
```
3. Run the install.sh executable inside the arduino folder: 
```
cd /opt/arduino-#.#.#
./install.sh
```

## Setting up for the Teensy
1. Download Linux version of Teensieduino 1.39 ([link](https://www.pjrc.com/teensy/td_download.html))
2. Navigate to Downloads folder and make the Teensieduino file an executable: `chmod +x <Teensieduino file>` _(in_ `~/Downloads` _)_
3. Run the executable and navigate the install window that follows: `./<Teensieduino file`
4. Upon being asked the location for install, select your newly installed arduino folder in /opt: _(in_ `/opt/<arduino>` _)_
5. Go into oak/Teensy Patch and copy the resulting files into `/opt/<arduino>/hardware/teensy/avr/cores/teensy3 

## Setting up Rosserial
*Note: This process is necessary because Rosserial on Indigo has not been updated to allow class members to be callbacks for subscribers. A pull request has been submitted to fix the problem, and these commands may be deprecated in the future.*
1. Clone [olinrobotics/rosserial](https://github.com/olinrobotics/rosserial) into your catkin workspace source directory: `git clone https://github.com/olinrobotics/rosserial.git` _(in_ `??/catkin_ws/src`_)_
2. Remove your current version of rosserial, if you have it: `sudo apt-get remove ros-indigo-rosserial` _(anywhere)_
3. checkout the indigo devel branch within the rosserial directory that you just cloned. `git checkout indigo-devel` _(in_ `??/catkin_ws/src/rosserial`_)_
4. Catkin make in your catkin workspace: `catkin_make` _(in_ `??/catkin_ws`_)_
5. go to the libraries folder in your arduino install and remove the ros_lib folder: `rm -rf ros_lib` _(in_ `??/<sketchbook>/libraries`_)_ ([reference](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup)) _(If you don't have ros_lib, go to the next step)_
6. Regenerate the ros_libfolder: `rosrun rosserial_arduino make_libraries.py .` _(in_ '??/<sketchbook>/libraries`_)_

*Connor Novak last edited on 17/08/04* <br/>