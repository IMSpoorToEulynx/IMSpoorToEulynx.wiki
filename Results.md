This wiki covers the results of my internship from the past 90 days. 

## The original plan

The original plan has not changed over time. It has been described well in the [Project Summary](Project-Summary). The stakeholders were open to any kind of approach, so instinctively I chose what I knew best, which is C#.

During development, I had documentation of both EULYNX and IMSpoor at hand. This helped tremendously with understanding everything that was going on.
This documentation is available at the following URLS:

* [EULYNX Documentation](https://ijzerweg.nl/EULYNXDP/)
* [IMSpoor Documentation](https://confluence.rigd-loxia.nl/display/IMSP/Uitwissel+Model+IMSpoor+XML+1.2.3)

A reflection on my internship can be found on the [reflection](Reflection) page.

## Application Results

### Main view
<img src="https://user-images.githubusercontent.com/24968079/104227411-a4d99200-5449-11eb-849f-027a6a790f31.png" height="250"/>

The application is easy to use for users. When firing it up, the main view will be displayed first. Here, the user can select an IMSpoor or EULYNX XML file to import. If an IMSpoor XML is selected, it is first transformed into EULYNX format. Then, the EULYNX format can be saved, and the topology view is opened.

The transformation has been most of the work during this internship since both models vary severely in structure.

### Topology view
<img src="https://user-images.githubusercontent.com/24968079/104227596-f41fc280-5449-11eb-9c55-179182d9fc1f.png" height="250"/>

The topology view gives us an insight into the EULYNX graph by displaying it in a graph viewer. This view also gives us the opportunity to execute algorithms on the selected graph. Currently, there's the option for a destination finding algorithm, a pathfinding algorithm, and a net entity locating algorithm.

### Destination finding
<img src="https://user-images.githubusercontent.com/24968079/104227743-26312480-544a-11eb-820a-fd13bbbc6933.png" height="250"/>

To find destinations from a selected node, first, select the node you want to find destinations for. Make sure it is also selected in the top dropdown box in the `Path finder` section. Then, click the `Possible paths` button, which should result in the infobox showing us information about found destinations. To include traversed nodes instead of only final destinations, make sure to check the `Include passed elements` checkbox.

### Pathfinding
<img src="https://user-images.githubusercontent.com/24968079/104227797-3a752180-544a-11eb-96f1-79ce6c205f74.png" height="250"/>

To find the shortest path between two nodes, first, select a node by clicking on one visually, then, select another one. Verify that both nodes are also visible in both dropdown boxes in the `Path finder` section. To execute the pathfinding algorithm, click the `Find path` button. This should result in the found path being highlighted, and the infobox showing detailed information about the selected path.

### Entity locating
<img src="https://user-images.githubusercontent.com/24968079/104227946-714b3780-544a-11eb-9f44-4714446f2da1.png" height="250" />

To locate entities, such as signals, alongside a path, first, select a path using the pathfinder algorithm. Then, click the `Net entities` button in the `Info` section, which should result in the info box showing entities alongside the path. To go back to path details, click the `Details` button.

### More data
The application can easily handle bigger amounts of data to translate since it was set up to support that and all algorithmic functionality work as expected. The one downside currently is the graph view, which is not optimized for this large amount of data. By default, it looks like the following.

<img src="https://user-images.githubusercontent.com/24968079/104230186-883f5900-544d-11eb-9f80-221cc4f2fed7.png" height="250"/>

This is unusable until you zoom in. Then, the data becomes a lot more clear to the user. Still, it isn't portrayed in a way rail operators would like to receive it.

<img src="https://user-images.githubusercontent.com/24968079/104230348-bf156f00-544d-11eb-9acd-b3c355bcc872.png" height="250" />

This is a point of improvement for the application, but I simply didn't have enough time to implement this feature. There will probably be packages that simplify this task for the web, but not for Windows Forms. A new frontend application will have to be created to implement that, which can be done quite easily because of the way the app has been set up.