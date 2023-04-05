[<--](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/1-Install-Ardupilot) Go to previous step

These next steps assume that the steps in Setup: Installing Mavros and ArduCopter have been completed, which still work on a non-companion computer system.
# Configure waf for SITL execution and build copter
SITL enables code to be executed as if appropriate hardware was connected

       $ ./waf configure --board sitl
       $ ./waf copter


# Launch the simulator
Use the -w flag to wipe the virtual EEPROM and load default parameters for the vehicle (Must make sure you're in the ardupilot/ArduCopter directory)

       $ sim_vehicle.py -w

Let this command run to completion, then Ctrl-C to end the simulation. You will know the command finished when the only print is a battery status.

# Run the simulator

In order to see all available aircrafts, use:

       $ sim_vehicle.py --help

To launch a standard quadcopter in the ardupilot/ArduCopter directory, use:

       $ sim_vehicle.py -f quad --console --map --osd

Once everything finishes, you should see several windows open up like below.

![Screen Shot 2023-04-03 at 2 05 33 PM](https://user-images.githubusercontent.com/123421742/229615603-fcb87884-f819-4dfd-a4e3-5288400411b5.png)

# Verify that everything is working

To verify the simulation is working, run these commands:

       mode GUIDED

This sets the UAV to guided mode, keeping your GPS and altitude.

       arm throttle

This arms the motors.

       takeoff 10

This will make the UAV takeoff and climb to an altitude of 10 meters above ground level (AGL). To see all commands, you can run the help command. You can also interact with the UAV by right-clicking on the map.

# Add a new location

You can add a new location for the UAV in

       ardupilot/Tools/autotest

Then open locations.txt with

       $ nano locations.txt

Add the following line to make the UAV start at the Mines Survey Field

       CSM_SurveyField=39.73989738034448,-105.22151797421623,1804,0

You can then launch the simulator starting at the survey field using:

       $ sim_vehicle.py -f quad -L CSM_SurveyField --console --map --osd

This launches a 2D simulator for an ardupilot UAV, which is sufficient for simple route testing. 

[-->](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/3-Install-NS3) Go to next step