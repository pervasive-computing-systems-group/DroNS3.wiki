[<--](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/2-Run-Simulation) Go to previous step

NS3 can be installed by performing the following steps. These steps are verified with Ubuntu 20.04. A great resource to understand NS3 is found [here](https://www.nsnam.org/docs/release/3.36/tutorial/singlehtml/index.html).

# Pre-install Requisite

Run through the list of pre-reqs [here](https://www.nsnam.org/wiki/Installation#Ubuntu.2FDebian.2FMint). Not all commands need to be run. Decide if the command apply or are likely to be used with NS3.

# Download

Go to the [NS3 releases page](https://www.nsnam.org/releases/), select the chosen release, and click on the “this link” under the Download section to start downloading NS3.

# Unpack

Unpack the archive downloaded above in a preferred location.

# Adding drone-to-sensor.cc

In the scratch folder of this repo, you can find a file named drone-to-sensor.cc. Move this file into the scratch folder of NS3.

# Find documentation resources

Back on the releases page for the targeted build, click on the “this link” under the Documentation section to be redirected to a new page that shows documentation resources for the version of NS3 that was downloaded.

# Go to tutorial

On the Documentation page, select the preferred version of the tutorial (single-page HTML format is often preferred).

# Build

To build, either follow the Quick Start : Building and testing ns-3 instructions or follow the Getting Started : Building ns-3 section. It is recommended to use the ./ns3 tool over the build.py script or bake.

# Get started

To get started using NS3, reading through the Conceptual Overview section is recommended. This will explain how the simulator works from a conceptual level and how its parts are used from a practical level.

Go to next step [-->](https://github.com/pervasive-computing-systems-group/DroNS3pilot_sim/wiki/4-Run-Autopilot)