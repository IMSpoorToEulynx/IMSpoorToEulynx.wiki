On this page I will be describing the basic structure of the application.

## Top-level diagram
![](http://jurjenverbruggen.nl/drops/prorail/images/Container_diagram.png)

This is a container diagram, which shows the top-level structure of the application. A user accesses the app through the Form application. This applications provides an interface to interact with.<br/>
The Form application uses the Services layer to do everything for them. The Services layer contains all logic that is used by the application.<br/>
Both the Form and Services layers make use of the Models layer, where all classes are defined.


## Form application diagram
![](http://jurjenverbruggen.nl/drops/prorail/images/Component%20Diagram-Form%20Application.png)

## Services diagram
![](http://jurjenverbruggen.nl/drops/prorail/images/Component%20Diagram-Services.png)

## Models diagram
![](http://jurjenverbruggen.nl/drops/prorail/images/Component%20Diagram-Models.png)
