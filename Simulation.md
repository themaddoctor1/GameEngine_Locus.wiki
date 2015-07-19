## Overview

The simulation portion of the engine is merely a framework that is almost entirely up to the user to make functional. To start the simulation, one simply needs to call `startSimulation()` in the WorldManager class. To make the program function, one needs to edit the `executePhysics(double time)` method to make use of the World class. `time` is a variable that stores how long the cycle is (basically, the simulation should run such that `time` seconds has passed in the simulation from the beginning to the end. The value of `time` will equal the amount of time the last cycle took to execute, meaning that slower machines will not simulate things as accurately, and why two different computers can and usually will yield different results.

## Classes and Packages

### Directly Used

[world.*](https://github.com/themaddoctor1/GameEngine_Locus/blob/master/src/world)