[<--](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/3-Install-NS3) Go to previous step
# Update defines.py for your Machine
Paths to NS3, the mission directory, and the LHK executable are hardcoded within defines.py. Before running the autopilot, update these paths to be accurate to your machine. 

# Running Ardupilot
In one terminal, navigate into the ardupilot/ArduCopter directory, then run it by entering:

   `$ sim_vehicle.py -f quad --console --map --osd`
# Running Autopilot
In a second terminal, clone this repo:

   `$ git clone https://github.com/pervasive-computing-systems-group/DroNS3`

Then navigate into directory, and run the simulation by entering:

   `$ python3 simulation.py`

The autopilot should be successfully running now. If desired, a custom mission can be used as well.

[-->](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/Create-Your-Own-Mission) Create your own mission