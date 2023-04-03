These next steps assume that the steps in Setup: Installing Mavros and ArduCopter have been completed, which still work on a non-companion computer system.
# Configure waf for SITL execution and build copter
SITL enables code to be executed as if appropriate hardware was connected
      $ ./waf configure --board sitl
      $ ./waf copter
