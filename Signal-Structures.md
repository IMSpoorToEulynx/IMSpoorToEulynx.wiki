## Issue

Signals for railways can be mounted in various ways. The most obvious way is to attach a single Signal to a pole next to a track. But often, signals are attached to other structures. One of these structures is a signal gantry.

Both railway models differ in how they store this data, and it is not as easily mappable. This wiki will describe the difference in taxonomy and will address a solution on how to solve it.

## Gantries in EULYNX
Eulynx has a very specific way of defining signal structures. <br>
Its building blocks are Fixings. A Fixing is of a specific type, i.e. foundation, post, or gantry. That instance of a Fixing can support other instances of a Fixing too.<br>
Every Fixing can support multiple Signal Frames. A Signal Frame is quite literally a carrier for i.e. signals, but it can carry other information too.

### Implementation of signal structure in EULYNX and IMSpoor

**Considering the following structure:**

<img src="https://user-images.githubusercontent.com/24968079/100080327-fc924e80-2e45-11eb-9ff5-505eab4c957a.png" height="300"/>

**An implementation of a signal structure in EULYNX in YAML**
```yaml
# Option 1
Fixing: &myFixingFoundationA
  isOfFixingType: FixingTypes.foundation
  supports:
  - *myFixingPoleA

Fixing: &myFixingPoleA
  isOfFixingType: FixingTypes.pole
  supports:
  - *myFixingGantry

# Option 2
Fixing: &myFixingPostB
  isOfFixingType: FixingTypes.post
  supports:
  - *myFixingGantry

# Horizontal structure being held up by posts
Fixing: &myFixingGantry
  isOfFixingType: FixingTypes.gantry
  supports:
  - *myFixingSignalPoleA
  - *myFixingSignalPoleB

# Poles on gantry holding signal
Fixing: &myFixingSignalPoleA
  isOfFixingType: FixingTypes.pole
  supportsSignalFrame: *mySignalFrameA

Fixing: &myFixingSignalPoleB
  isOfFixingType: FixingTypes.pole
  supportsSignalFrame: *mySignalFrameB

# Signal Frames
SignalFrame: &mySignalFrameA
  fixed: false # True if signalframe cannot edit its state, False for controlled states
  isOfSignalFrameType: SignalFrameTypes.main # Mapping not clear
  hasAspect: 
  - *myAspect_Red
  - *myAspect_Yellow
  - *myAspect_Green

SignalFrame: &mySignalFrameB
  fixed: false
  isOfSignalFrameType: SignalFrameTypes.main
  hasAspect: 
  - *myAspect_Red
  - *myAspect_Yellow
  - *myAspect_Green

# Signals
LightSignal: &mySignalA
  hasSignalFrame: *mySignalFrameA
  refersToRtmSignal: 
  showsDefaultActiveAspectSet: *myActiveAspectSet_Stop

LightSignal: &mySignalB
  hasSignalFrame: *mySignalFrameB
  refersToRtmSignal: 
  showsDefaultActiveAspectSet: *myActiveAspectSet_Stop

# Define all messages a signal can show
# Messages that arent defined beforehand like below, will not validate when trying to be used
SignalAndMessage: &mySignalMessageA_Stop
  appliesToSignal: *mySignalA
  showsMessage: *myActiveAspectSet_Stop

SignalAndMessage: &mySignalMessageA_ProceedWithCaution
  appliesToSignal: *mySignalA
  showsMessage: *myActiveAspectSet_ProceedWithCaution
  
SignalAndMessage: &mySignalMessageA_Go
  appliesToSignal: *mySignalA
  showsMessage: *myActiveAspectSet_Go

SignalAndMessage: &mySignalMessageB_Stop
  appliesToSignal: *mySignalB
  showsMessage: *myActiveAspectSet_Stop

SignalAndMessage: &mySignalMessageB_ProceedWithCaution
  appliesToSignal: *mySignalB
  showsMessage: *myActiveAspectSet_ProceedWithCaution
  
SignalAndMessage: &mySignalMessageB_Go
  appliesToSignal: *mySignalB
  showsMessage: *myActiveAspectSet_Go

# Defining messages
# Disclaimer: These messages are assumed, thus probably not accurate
ActiveAspectSet: &myActiveAspectSet_Stop
  semantic: "Stop before signal"
  isComposedOfActiveAspect:
  - *myAspect_Red

ActiveAspectSet: &myActiveAspectSet_ProceedWithCaution
  semantic: "Proceed with caution"
  isComposedOfActiveAspect:
  - *myAspect_Yellow

ActiveAspectSet: &myActiveAspectSet_Go
  semantic: "Track free to continue"
  isComposedOfActiveAspect:
  - *myAspect_Green

# Defining message components
# These are building blocks to build a message, that can be displayed at a signal.
ActiveAspect: &myAspect_Red
  isOfAspectDeactivationType: AspectDeactivationTypes.technicallyTriggered

ActiveAspect: &myAspect_Yellow
  isOfAspectDeactivationType: AspectDeactivationTypes.technicallyTriggered

ActiveAspect: &myAspect_Green
  isOfAspectDeactivationType: AspectDeactivationTypes.technicallyTriggered
```

## Gantries in IMSpoor
Signals in IMSpoor can have references to gantries that they are attached to.<br>
Gantries consist of multiple Pole and Girder (horizontal beam) instances.<br>
A pole has a single geographic point location. <br>
A girder has a line location, which tells us where both ends of this girder lie geographically. It is only geographically, and girders do not have references to poles or anything.<br>
The gantry itself has a line location as well, based on the locations of the poles. <br>

**An implementation of a signal structure in IMSpoor in YAML**

```yaml
Signal: &mySignalA
  gantryRef: *myGantry
  signalType: tSignalEnum.Controlled # Controlled signal types always have 3 lamps, Rood geel groen
  signalPosition: tSignalPositionEnum.Elevated 
  hasShuntingIndicator: tTrueFalseEnum.False
  hasSpreaderLens: tTrueFalseEnum.True
  hasDangerSign: tTrueFalseEnum.False
  isMountedOnGantry: tTrueFalseEnum.True
  isOutOfService: tTrueFalseEnum.False
  hasArrowMarker: tTrueFalseEnum.False
  hasWhiteLamp: tTrueFalseEnum.False
  hasDirectionIndicator: tTrueFalseEnum.False
  isDimmable: tTrueFalseEnum.Unknown
  hasHardwareInput: tTrueFalseEnum.Unknown
  hasWhitebarETCSIndicator: tTrueFalseEnum.Unknown
#  RailConnectionInfo: &myRailConnectionInfo
  IlluminatedSign: # No idea..
    illuminatedSignType: tIlluminatedSignTypeEnum.TunnelRegime
    text: ""
    isIntegrated: tTrueFalseEnum.True
    Location:
      GeographicLocation:
#       ...
#  Can have multiple IlluminatedSign elements, but also ReflectorPosts are often present, though on a different location.

Signal: &mySignalB
  gantryRef: *myGantry
#  ...

Gantry: &myGantry
  hasBridge: tTrueFalseEnum.Unknown
  Girder:
  - Girder:
      Location:
        GeographicLocation:
          azimuth: "0.0"
          accuracy: "25"
          LineString:
            coordinates:
              "0.00,0.00 1.00,1.00"
  Pole:
  - Pole:
      Location:
        GeographicLocation:
        # ...
  - Pole:
      Location:
        GeographicLocation:
        # ...
```

## Mapping
The structure of IMSpoor can be mapped to EULYNX as follows:

![](https://user-images.githubusercontent.com/24968079/104241224-9f864280-545d-11eb-9975-c2f7f03411bf.png)