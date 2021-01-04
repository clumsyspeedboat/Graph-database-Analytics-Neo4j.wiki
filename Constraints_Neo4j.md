In most graphs, you will want to provide uniqueness for some properties of the nodes in the graph. In addition, you may want to enforce the creation of mandatory properties for selected nodes. These are called constraints in a Neo4j graph data model and are typically defined during the graph data modeling phase of your application development. </br>

If you want to ensure that all nodes or relationships of a specific type (label) must set values for certain properties? </br>

Another scenario with graph data is where you want to ensure that a set of property values for nodes of the same type have a unique value. This is the same thing as a primary key in a relational database. </br>

In Neo4j, you can use Cypher to:

* Add a uniqueness constraint that ensures that a value for a property is unique for all nodes of that type.

* Add an existence constraint that ensures that when a node or relationship is created or modified, it must have certain properties set.

* Add a node key that ensures that a set of values for properties of a node of a given type is unique. </br>

