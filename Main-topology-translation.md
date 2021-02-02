To start off with this algorithm, we need a basic translation of topology.
The current IMSpoor model must map to EULYNX by calling one function only. All child elements of this top-level model should be recursively translated along. 

## Dissimilarities
There are various dissimilarities between our two topology models we should know of, before starting out with the translation. Herefore we will take a closer look at the designs of either model. Graphs are central to either topology model. A graph defines nodes and connecting edges. ProRail's IMSPoor model considers edges to be tracks (spoortakken) whilst turnouts map to nodes. EULYNX' RailTopoModel (RTM) maps tracks to nodes and connections between tracks to edges.  

![Topology abstraction](https://jurjenverbruggen.nl/drops/prorail/images/Track%20access%20abstraction.png)

In the illustration above, we can see an abstraction of a situation possible within the railway section. The railway diverges into two separate tracks. The train on the left side of the track can go on either track, without any limitations. However, if a train were to come from the bottom-right track, it would only be able to ride straight through to the left side, and not to the upper-right section of the railway. Ordinary graphs, where a point maps to a node and a track to an edge can't represent this restriction to "navigability".

Both IMSpoor and EULYNX have solved this standard problem in their own separate ways. We will take a closer look at both solutions.

### IMSpoor
![Topology IMSpoor](https://jurjenverbruggen.nl/drops/prorail/images/Track%20access%20IMSpoor.png)

IMSpoor works with elements named **MicroLink** and **MicroNode**. A piece of track is associated with the MicroLink element, which connects to two MicroNode elements, which can be associated with junctions. These two elements make up the foundation of IMSpoor topology.

These two elements alone can not account for the problem introduced earlier. To solve this, NodePorts and Jumpers were introduced. These two elements take care of valid routing withing a MicroNode. 
Each MicroLink that is connected to a MicroNode, has a unique port by which it can access other MicroLinks. But as expected, it will not be connected to every other port within that MicroNode by default. To register valid connections between MicroNode ports, an instance of the Jumper class will be applied. This Jumper connects two inner ports with each other, telling the system that it can be crossed.

![Topology IMSpoor ERD](https://jurjenverbruggen.nl/drops/prorail/images/Track%20access%20IMSpoor%20[ERD].png)

Here is a more specified look at the element relations. 

### EULYNX
![Topology EULYNX](https://jurjenverbruggen.nl/drops/prorail/images/Track%20access%20EULYNX.png)

EULYNX's basic topology works with only two elements, is less complex than IMSpoor, and yet is just as effective. Pieces of the track are represented by so-called **PositioningNetElement** elements, and are connected by **PositionedRelation** elements. The "positioning" means that the connections are positioned at the start or end of a net element. A "net element" is a topological element of the graph.
The PositioningNetElement element only contains little information to identify the piece of track. PositionedRelation elements connect those tracks where a train can travel, informing the system where a train can go at the end of a piece of track.

![Topology EULYNX ERD](https://jurjenverbruggen.nl/drops/prorail/images/Track%20access%20EULYNX%20[ERD].png)

## Translation

The algorithm of changing the format of a model is rather complex but can be executed by one top-level function. All child entities related to the model will be translated along with it.

### Top-level
![IMSpoor-EULYNX translation](https://jurjenverbruggen.nl/drops/prorail/images/Basic%20Topology%20Translation%20Algorithm.png)

> - [PositionedRelation specification](#positionedrelation-specification)
> - [PositioningNetElement specification](#positioningnetelement-specification)

### PositionedRelation specification
![IMSpoor-EULYNX translation - PositionedRelation specification](https://jurjenverbruggen.nl/drops/prorail/images/Basic%20Topology%20Translation%20Algorithm-Get%20PositionedRelation[]%20by%20RailTopology.png)

### PositioningNetElement specification
![IMSpoor-EULYNX translation - PositioningNetElement specification](https://jurjenverbruggen.nl/drops/prorail/images/Basic%20Topology%20Translation%20Algorithm-Get%20PositioningNetElement[]%20by%20MicroLinks[].png)

