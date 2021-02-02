## EULYNX

Eulynx's topology is built up with PositioningNetElements and PositionedRelations. This network gives us the plain topology of the railway but doesn't specify specific elements.

![](https://user-images.githubusercontent.com/24968079/99375748-5afa8280-28c4-11eb-8cdc-2d8ceaf5fc2e.png)

As seen in the schema above, EULYNX has points in addition to that basic topology. These points can be used for various elements, but in this case, they are used for specifying points of a switch, specifically the splitting point of the track.


## IMSpoor

IMSpoor uses nodes and micro nodes for its main topology. In its micro node is defined to which track you can go based on your current track. This is done through node ports, a port through where you enter a micro node and connecting those ports internally with jumpers to other ports. This is how relations between tracks are defined.<br>
Within these jumpers, several passage-references are defined. Passages are essentially an internal thing, that happens within the micro node and is parallel to the jumpers. Lets us clarify with an example.

![](https://user-images.githubusercontent.com/24968079/99517490-b9d8fe00-298f-11eb-90e6-e5a3b3635a6e.png)

In the picture above, you see a node in IMSpoor's topology. The whole intersection or yellow part is seen as one micro node, connecting 4 micro links to itself. Each black piece of track, or micro link, is connected to the micro node at a port.<br>
Jumpers define to which ports you can go when you're at a certain other port. When passing a jumper, you can come across multiple Passages.<br>
The blue arrows point to the passages that exist on the intersection. 

Let's say you are at point P, and you want to cross the micro node. You're connecting to the node through port 0. Visually, you can see that port 0 at P can go to the ports leading to Q and S (port 1 and 2), but not the port for track T (port 3). Thus, there are jumpers defined that you can go from port 0 to port 1 and 2, but not 3.<br>
When you cross from P to Q, you will encounter passages P, P-Q, and Q. These are the individual pieces of the track of the intersection.

The following illustrations are more examples of how intersections are set up in IMSpoor.

![image](https://user-images.githubusercontent.com/24968079/99519670-75029680-2992-11eb-96d5-e0ac65b002bd.png)<br>
![image](https://user-images.githubusercontent.com/24968079/99519686-792eb400-2992-11eb-8108-f787d6dfe998.png)


