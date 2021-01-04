In most graphs, you will want to provide uniqueness for some properties of the nodes in the graph. In addition, you may want to enforce the creation of mandatory properties for selected nodes. These are called constraints in a Neo4j graph data model and are typically defined during the graph data modeling phase of your application development. </br>

If you want to ensure that all nodes or relationships of a specific type (label) must set values for certain properties? </br>

Another scenario with graph data is where you want to ensure that a set of property values for nodes of the same type have a unique value. This is the same thing as a primary key in a relational database. </br>

In Neo4j, you can use Cypher to:

* Add a uniqueness constraint that ensures that a value for a property is unique for all nodes of that type.

* Add an existence constraint that ensures that when a node or relationship is created or modified, it must have certain properties set.

* Add a node key that ensures that a set of values for properties of a node of a given type is unique. </br>

### Ensuring that a property value for a node is unique (UNIQUENESS CONSTRAINT):

You add a uniqueness constraint to the graph by creating a constraint that asserts that a particular node property is unique in the graph for a particular type of node.
Here is an example for ensuring that the title for a node of type Movie is unique:

> CREATE CONSTRAINT UniqueMovieTitleConstraint ON (m:Movie) ASSERT m.title IS UNIQUE


Although the name of the constraint, UniqueMovieTitleConstraint is optional, Neo4j recommends that you name it. Otherwise, it will be given an auto-generated name. This Cypher statement will fail if the graph already has multiple Movie nodes with the same value for the title property. Note that you can create a uniqueness constraint, even if some Movie nodes do not have a title property.

And if we attempt to create a Movie with the title, The Matrix, the Cypher statement will fail because the graph already has a movie with that title.

### Ensuring that properties exist (EXISTENCE CONSTRAINT):

Having uniqueness for a property value is only useful in the graph if the property exists. In most cases, you will want your graph to also enforce the existence of properties, not only for those node properties that require uniqueness but for other nodes and relationships where you require a property to be set. Uniqueness constraints can only be created for nodes, but existence constraints can be created for node or relationship properties.

We know that in the Movie graph, all :REVIEWED relationships currently have a property, rating. We can create an existence constraint on that property as follows:
> CREATE CONSTRAINT ExistsREVIEWEDRating
> ON ()-[rel:REVIEWED]-() ASSERT exists(rel.rating)


### Retrieving constraints defined for the graph:

ou can query for the set of constraints defined in the graph as follows:
> CALL db.constraints()

### Dropping constraints:
Here we drop the existence constraint named ExistsREVIEWEDRating:

> DROP CONSTRAINT ExistsREVIEWEDRating

### Creating multi-property uniqueness/existence constraint: node key:

A node key is used to define the uniqueness and existence constraint for multiple properties of a node of a certain type. A node key is also used as a composite index in the graph.

Suppose that in our Movie graph, we will not allow a Person node to be created where both the name and born properties are the same. We can create a constraint that will be a node key to ensure that this uniqueness for the set of properties is asserted.

Here is an example to create this node key:
> CREATE CONSTRAINT UniqueNameBornConstraint
> ON (p:Person) ASSERT (p.name, p.born) IS NODE KEY


</br>

Source: "https://neo4j.com/graphacademy/training-intro-40/13-defining-constraints-data/"