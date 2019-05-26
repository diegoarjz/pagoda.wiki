Selector has multiple independent layers where above layers add more functionality by using the interfaces provided by layers below. These are illustrated in the following diagram.

![Layers in Selector](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/diegoarjz/selector/selscript/docs/layer_structure.ditaa)

* common: Provides core functionality that is available throughout all the other layers. These include assertions, loggers, profilers and code to handle execution statistics.
* math lib: Provides the core mathematics code available to the rest of the layers.
* geometry core: Geometry representation.
* parameter: Code that implements the parameter interfaces of procedural rules.
* geometry operations: Operations and manipulations on the geometry representation.
* procedural objects: Implements the object component system and operations on procedural objects.
* procedural graph: Implements the graph based system that defines the flow of procedural objects over the procedural operations.