[<--](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/4-Run-Autopilot) Go to previous step

To create a custom mission, write the commands into a file with the .pln extension with one command per line. 

| Number | Command | Description | Parameters |
| :------------: |:---------------:| :-----:| :-----: |
| 0 | GainAlt | The drone gains target_altitude (float) meters in altitude | [target_altitude] | 
| 1 | MoveToWaypoint | The drone moves to the specified location with an optional tolerance parameter |[east] [north] [up] [tolerance]|
| 2 | ReturnHome | The drone returns to its home location at the specified altitude (float) | [altitude] |
| 3 | Land | The drone decreases altitude until it reaches the ground | no parameters |
| 4 | Wait| The drone waits a specified amount of time (float) | [wait_time] |
| 5 | CollectDataGeneral | Calls NS3 simulator functionality and reports if connection was successful with optional parameters of a simulation boolean, payload, delay boolean, and collection time | [node_east] [node_north] [node_up] [power] [telem] [sim] [payload] [delay] [collect_time]|
| 6+ | Custom Commands | User specified commands: A list of commands (references to the command classes, not command objects) that inherit from commands. Command must be passed into the optional argument custom_commands. These commands must each take a vehicle parameter, a reference to the mission, and a single array object whose elements are the intended parameters.| varies |