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
