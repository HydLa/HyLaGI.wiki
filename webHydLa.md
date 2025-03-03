## Overview

webHydLa is a web interface for HydLa programs, which is currently available online at
http://webhydla.ueda.info.waseda.ac.jp/.
webHydLa can also be run locally by downloading it from
https://github.com/HydLa/webHydLa.

The features of webHydLa include

- syntax highlighting for HydLa and
- 3D/2D visualization of parametrized trajectories.

## Screenshot

<img src="https://github.com/user-attachments/assets/a1d9e2c1-547a-4ddb-9bba-9ff17d93c7db" width="65%"/> 

<img src="https://github.com/user-attachments/assets/7cc1cdcb-0fa2-45a2-86b6-199c9ee771fe" width="65%"/> 

## Usage
- Edit your program on the upper frame.
- Simulate your program by pushing the red "Run" button.
- The result will be displayed in the lower frame that appears by scrolling the page.
- The number of phases and/or the period of simulation can be specified in the upper frame.  Their default values in each model can be specified in a comment line of the model as follows:
    - To simulate the model for 10 phases by default, say

          //#hylagi -p 10

    - To simulate it for 6 seconds, say

          //#hylagi -t 6

- The control panel provides various parameters for visualization.
