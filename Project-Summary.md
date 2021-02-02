IMSpoorToEulynx is a project that originated from the gap between IMSpoor and EULYNX. The project provides a bridge between both models and keeps the change of these models over time in mind. On the grounds of compatibility, an export function of the transformed model is also available. IMSpoorToEulynx also provides the possibility to add any functionality that is applicable to the EULYNX model, such as pathfinding or locating entities on a network.

## Translation
The IMSpoor to EULYNX translation is done in several steps.
1. An XML file is read and loaded into memory
2. The XML data in memory is projected onto the IMSpoor c# model
3. Run the mapping logic from IMSpoor to Eulynx in c#
4. Serialize the new Eulynx data to Eulynx XML format

## Topology inspector
The topology inspector can be opened after IMSpoor is translated to EULYNX, or after a EULYNX XML file is loaded.
The inspector shows us a simple topology structure, which can be interacted with.

## Extensions
Extensions demonstrate how the graph structure of EULYNX data can be used to add advanced functionality that reaches beyond standard CRUD requests.

### Destination finder
The destination finder can find reachable destinations from a certain point within the network. After the execution of the destination finder, its result can be used in the pathfinder.

### Path finder
The pathfinder gives us the shortest path to a certain destination from a certain point within the network. This selects a path, which can be used by extensions such as the net entity locator.

### Net entity locator
The net entity locator can find entities that are next to a path. A set of information with details about the entities, such as location and order, will be returned.

## Getting started
Get started by clicking the following link: [Project Handover Manual](Project-Handover-Manual)