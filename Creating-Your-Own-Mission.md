To create your own mission, write the commands into a file with the .pln extension with one command per line. This file can then be passed into the CollectWSNData class.

| Command  | Description | Parameters |
| :------------: |:---------------:| :-----:|
| 0 | Fly to waypoint relative to home location | [relative x] [relative y] [relative altitude] | 
| 1 | Connect to WSN Node    | [node number] [communication power] |
| 2 | Set mission altitude | [mission altitude] |