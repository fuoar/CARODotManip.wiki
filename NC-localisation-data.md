We rely on substrates with grids of metallic markers together with a steering mirror to localise emitters in a reproducible manner. Three types of spatial information can be saved with each dataset:

## Marker position
Before starting an XYMap, the user can set the nearest marker position

![image](https://user-images.githubusercontent.com/19963573/162544062-4feaba38-6ca8-40b1-a2d7-892d45ed6c0d.png)

where setting marker position `1x1` as in the image is the convention we use for irrelevant marker position.

The marker position is saved with each dataset in field `Marker`.

## Piezos readout
NC localisation at large scale can alternatively be obtained from the output of the nanopositioners by activating the connection with the ANC350.

The three piezos position is saved with each dataset in field `Att`.

## FSM position
In addition to these large scale localisation data, the steering mirror position at which measurements are made is saved together with measurements.

The steering mirror position is saved with each dataset in field `FSM`.