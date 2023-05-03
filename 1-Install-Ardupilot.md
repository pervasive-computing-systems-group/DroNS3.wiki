[<--](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/Home) Go back to homepage

This section will explain the process of installing MAVROS and ARDUCOPTER onto a linux system. This setup is required for both drones and any system hoping to simulate autopilot code execution. This process has been tested with Ubuntu 20.04.



# Setup Prerequisites:
		
Update Ubuntu:
			
       $ sudo apt-get update
       $ sudo apt-get upgrade

Before installation, make sure that python (preferably python3) is installed on the system. For example:

       $ sudo apt install python3
		

# Install Dronekit and MAVProxy:

       $ pip install mavproxy
       $ pip install dronekit

# Clone and enter the ARDUPILOT repo: 

       $ git clone --recursive https://github.com/ArduPilot/ardupilot.git
       $ cd ardupilot

# Checkout a version of Copter.
Copter-4.3.2 is what was used, a newer version can be experimented with as well.

       $ git checkout Copter-<version number>

# Run submodule updates, install the required packages, and reload the PATH:

       $ git submodule update --init --recursive
       $ Tools/environment_install/install-prereqs-ubuntu.sh -y
       $ . ~/.profile

# Configure waf for SITL execution and build copter
SITL enables code to be executed as if appropriate hardware was connected

       $ ./waf configure --board sitl
       $ ./waf copter


[-->](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/2-Setup-Simulation) Go to the next step