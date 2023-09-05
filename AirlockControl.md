# AirlockControl
## Programmable Block Setup
1. Create at least one airlock.
1. (Optional) Set CustomData on the Programmable Block for controlling the IGC Transmission of the airlock state. See [Status Updates](#status-updates)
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
  
## Status Updates
Every 100 ticks (UpdateType.Update100) this script sends or broadcasts the status of the airlocks. By default, it will broadcast to the current construct (same ship) with tag `airlock-status`. You can configure this behavior in the Programmable Block's CustomData.

### Configuring Broadcast
You can configure the broadcasting behavior in the CustomData of the Programmable block for this script. All the following options must be put in a `[output]` section.
* `sReceiverName`: (string) Name of the block to send a unicast message to. If this block is found it will prevent sending a broadcast message.
* `sTag`: (string) Name of the tag for the message. Defaults to `airlock-status`
* `sTransmissionDistance`: (string) Controls the distance for broadcast transmissions. Does not impact unicast transmissions. Possible options include: `CurentConstruct`(default), `AntennaRelay`, `ConnectedConstructs`, `TransmissionDistanceMax`
* `bForceBroadcast`: (bool) Forces sending the broadcast message even if a unicast receiver is provided

### Broadcast Data
The broadcast data is in ini format so it can be read by using the MyIni class. Data will be organized into sections for each airlock with an index number as their section header. The index number may change so do not rely on it.

[#]
* `sName`: (string) Name of the airlock
* `sStatus`: (string) Status of the Airlock, possible values: `Pressurized`, `Pressurizing`, `Depressurizing`, `Depressurized`
* `dOxygenFillRatio`: (double) Fill Ratio of the oxygen tanks. Range 0-1
* `bInteriorDoorsOpen`: (bool) true if any interior door is open
* `bExteriorDoorsOpen`: (bool) true if any exterior door is open
* `bInteriorDoorsLocked`: (bool) true if all interior doors are locked
* `bExteriorDoorsLocked`: (bool) true if all exterior doors are locked