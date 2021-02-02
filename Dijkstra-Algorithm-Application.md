The translation application supports Dijkstra's algorithm, also known as the shortest-path algorithm. It is integrated with the visualization view of the imported or converted EULYNX model.

## Interface

When a EULYNX model is loaded up, or an IMSpoor model is converted to EULYNX, the visualizer is fired up. It looks as follows.

<img src="https://jurjenverbruggen.nl/drops/prorail/images/Pathfinder%20overview.PNG" width="500px">
<img src="https://jurjenverbruggen.nl/drops/prorail/images/Pathfinder%20dropdown.PNG" width="500px">

The Pathfinder section is easily findable at the bottom left of the window, below the visualized model. Here you can find two dropdown menus, that contain all track IDs to select.


After selecting both the start and destination track, the pathfinder algorithm is ready for use.
The shortest path is clearly visualized by marking the path's tracks red.

<img src="https://jurjenverbruggen.nl/drops/prorail/images/Pathfinder%20foundpath.PNG" width="500px">

## App structure

The windows form application makes use of a pathfinder service, supplied by the Service layer. This means that multiple types of frontend applications can easily make use of this algorithm.

<img src="https://jurjenverbruggen.nl/drops/prorail/images/Dijkstra%20algorithm.png" width="300px" >
