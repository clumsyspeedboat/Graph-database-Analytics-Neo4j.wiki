### indexes in Neo4j:

The uniqueness and node key constraints that you add to a graph are essentially single-property and composite indexes respectively. Indexes are used to improve initial node lookup performance, but they require additional storage in the graph to maintain and also add to the cost of creating or modifying property values that are indexed. Indexes store redundant data that point to nodes with the specific property value or values. Unlike SQL, there is no such thing as a primary key in Neo4j. You can have multiple properties on nodes that must be unique.

Single-property indexes are used for:
* Equality checks =

* Range comparisons >,>=,<, <=

* List membership IN

* String comparisons STARTS WITH, ENDS WITH, CONTAINS

* Existence checks exists()

* Spatial distance searches distance()

* Spatial bounding searches point()

### Creating a single-property index:
You create an index to improve graph engine performance. A uniqueness constraint on a property is an index so you need not create an index for any properties you have created uniqueness constraints for. An index on its own does not guarantee uniqueness.

Here is an example of how we create a single-property index on the released property of all nodes of type Movie:

> CREATE INDEX MovieReleased FOR (m:Movie) ON (m.released)


### Creating composite indexes:
If a set of properties for a node must be unique for every node, then you should create a constraint as a node key, rather than an index.

If, however, there can be duplication for a set of property values, but you want faster access to them, then you can create a composite index. A composite index is based upon multiple properties for a node.

Suppose we added the property, videoFormat to every Movie node and set its value, based upon the released date of the movie as follows:

> MATCH (m:Movie)
> WHERE m.released >= 2000
> SET m.videoFormat = 'DVD';
> MATCH (m:Movie)
> WHERE m.released < 2000
> SET m.videoFormat = 'VHS'

Now that the graph has Movie nodes with both the properties, released and videoFormat, we can create a composite index on these properties as follows:

> CREATE INDEX MovieReleasedVideoFormat FOR (m:Movie) ON (m.released, m.videoFormat)

### Creating full-text schema indexes:
A full-text schema index is based upon string values only, but they provide additional search capabilities that you do not get from property indexes. A full-text schema index can be used for:

Node or relationship properties.
* Single property or multiple properties.

* Single or multiple types of nodes (labels).

* Single or multiple types of relationships.

Rather than using Cypher syntax to create a full-text schema index, you call a procedure to create the index. The index is not used implicitly when you query the graph. You must call a procedure to start a query that uses the index. By default, the underlying implementation of a full-text schema index is Lucene. You can change the underlying index provider of any index.

Here is an example where we create a full-text schema index on data in the title property of Movie nodes and data in the name property of Person nodes:

> CALL db.index.fulltext.createNodeIndex(
>       'MovieTitlePersonName',['Movie', 'Person'], ['title', 'name'])

just as you can create a full-text schema index on properties of nodes, you can create a full-text schema index on properties of relationships. To do this you use: 
> CALL db.indexfulltext.createRelationshipIndex()

### Retrieving configured indexes:
After creating a full-text schema index, you can always get of listing of all existing indexes:

> CALL db.indexes()


### Using a full-text schema index:

To use a full-text schema index, you must call the query procedure that uses the index.

Here is an example where we want to find all movies and person names that contain the string Jerry:

>CALL db.index.fulltext.queryNodes(
>     'MovieTitlePersonName', 'Jerry') YIELD node
> RETURN node

Notice that we specify YIELD after calling the procedure. This enables us to use return values from the procedure. In this case, we return all nodes that are found in the graph that have either a title property or name property containing the string, Jerry.

### Managing Indexes:
You have already seen the three types of indexes in our database thus far using this Cypher statement:

> CALL db.indexes()

### Dropping an index:
To drop an index on a property, you simply use the DROP INDEX clause, specifying the name of the index:

> DROP INDEX MovieReleasedVideoFormat

### Dropping a full-text schema index:
To drop a full-text schema index, you must call the procedure. Here we drop the index that we created earlier:

> CALL db.index.fulltext.drop('MovieTitlePersonName')

Source: https://neo4j.com/graphacademy/training-intro-40/14-using-indexes/

