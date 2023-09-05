# AirlockControl
## Programmable Block Setup
1. Create at least one airlock.
1. (Optional) Set CustomData on the Programmable Block for controlling the IGC Transmission of the airlock state.
1. Recompile the Programmable Block

## Airlock Setup
1. Create your airlock with:
   1. A door with the word "Exterior" (case insensitive) in the name
   1. A door WITHOUT the word "Exterior" in the name
   1. An air vent
   1. An oxygen tank
   1. Optionally Lights
      1. Lights with "interior" in the name show green if the airlock is pressurized
      1. Lights with "exterior" in the name show green if the airlock is depressurized
      1. Lights with "cycle" in their name turn on while the airlock is cycling
1. Put all these blocks into a block group. The name of the block group becomes the Airlock Name, used later.
1. Recompile the Programmable Block
1. Create at least one button, probably one inside, and two on either side of the outside of the airlock.
   1. The button should trigger the programmable block with the command then the airlock name as parameters. For example:
      1. `cycle "My Port Airlock"`
   1. Options are: `cycle`, `cancel`, `release`

## Cycle
You can include an optional switch of `-interior` or `-exterior` to control which way the cycle will go. If you exclude these it will just change from its current direction to the other.

Example: `cycle "My Port Airlock" -interior` will cycle and open the airlock towards the interior.

## Release
This is for manual override of an airlock. Use with caution! This could cause decompression! You can use optional switches `-interior` and `-exterior` to manually open a specific door.

Example: `release "My Port Airlock" -exterior` will manually release the exterior door without cycling.
  
