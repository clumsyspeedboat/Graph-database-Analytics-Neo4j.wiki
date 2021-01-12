# Graph Database Management Systems

## Introduction 

The changing requirements of the current applications domains which traditional database failed to cover lead to the development of new database technologies such as Graph Databases. Just like its name suggests, the Graph database stores the data as well as its relation in a graph-like structure which makes traversing highly connected and complex data faster and easier.

Projects, where the importance of relations is equal to or more than the entities such as Biology, Web mining, Semantic web resulted in Graph databases to flourish and gave rise to numerous powerful Graph databases technology that is currently available in the market.

## Current leading Graph Databases

**ArangoDB** is a fully managed graph, multi-model database (key-value pairs, graphs, and JSON documents) that can be accessed with one declarative query language - AQL.  We can build high-performance applications and scale horizontally using all three data models to their full extent. 

**Neo4j** is the leading Graph databases that use Cypher as its Quering language. It implements an Object-oriented API, includes Neo4j BLoom for visual exploration, APOC procedures, and graph analytic algorithm libraries to extend the functionalities of Cypher.

**AllegroGraph** is a multimodel graph technology (employs a combination of document and graph technologies)with an elevated performance for highly complex and distributed data. AllegroGraph uses efficient memory management by combining disk-based storage which allows it to deal with up to a billion nodes. AllegroGraph provides an architecture through the REST protocol, which consists of a coordinated set of constraints, applied to components, connectors, and data elements within a distributed system. 

****HyperGraphDB**** is a general-purpose, open-source based on directed Hypergraphs. It is useful for modeling data for Knowledge management, AI, and bio-informatic projects and also can be used as an embedded object-oriented database for Java projects of all sizes.

****InfiniteGraph**** is a distributed graph database that is implemented in Java with core in c++ usually used in areas such as network management, healthcare, cybersecurity, Bioinformatics, and social networking.


## Motivation
To determine the most suitable graph database to be for the clinical knowledge graph it is crucial to compare the databases based on the sets of common features in them. We will also be considering the key features of the respective graph databases.


## Comparison of Graph Database Models 

### Based on whether a graph database implements database language, API, and GUI.
Unlike traditional databases, graph database does not have a standard querying language therefore each graph databases offers their own query language. For data operation and manipulation graph databases usually provide APIs.


| Graph Database | Querying language | API |GUI |
|----------------|-------------------|-----|----|
|ArangoGraph|AQL|JAVA|✓|
|Neo4j|Cypher|JAVA|-|
|AllegroGraph |SPARQL|Java, Python|✓|
|HyperGraphDB|SQL styled|JAVA|-|
|InfiniteGraph|GREMLIN|JAVA|-|

[1][2][3]


### Based on the type of graph supported

Simple graphs are defined as a set of nodes
(or vertices) connected by edges. A Hypergraph can have an edge to relate an arbitrary set of nodes (called
a hyperedge). Attributed graphs
are graphs where nodes and edges can contain attributes for
describing their properties

| Graph Database | Graph Type | 
|----------------|------------|
|ArangoGraph|Attributed graph|
|Neo4j|Attributed graph|
|AllegroGraph |Simple Graph, Hypergraph|
|HyperGraphDB|Hypergraphs|
|InfiniteGraph| Attributed graphs|

[1][3]



### Based on data storing and support for data storing
To compare the databases from the perspective of data storing, we have considered main memory, external memory, and back-end storage as well as if the implementation of indexes is supported. Since the graph databases deal with a huge amount of data, external memory storage can be considered as the main requirement.


| Graph Database | Main Memory| External Memory |Back-End Memory |Indexes|
|----------------|-------------------|-------------|-------------|--------|
|ArangoGraph|✓|✓|-|✓|
|Neo4j|✓|✓|-|✓|
|AllegroGraph |✓|✓|-|✓|
|HyperGraphDB|✓|✓|-|✓|
|InfiniteGraph|-|✓|-|✓|

[1]


### Based on the Data model.
In the most general sense, a data model is a collection of conceptual tools used to model representations of real-world entities and the relations among these entities.

| ArangoGraph | Neo4j| AllegroGraph |HyperGraphDB|InfiniteGraph|
|-----------|------|-------------|-----------|-------|
| Besides key-value store and document store, ArangoDB also supports graph store. It supports operations including traversal (e.g. breadth-first search, depth-first search), shortest path, etc.| Neo4j uses a Graph data model. Data is represented using nodes and relationships which is stored with properties in key-value style | AllegroGraph is a closed source triplestore that is designed to store RDF triples, which is standard formate for linked-data|Each tuple is called an atom, which is either a node or an edge that points to multiple nodes or edges. This DBMS uses BerkeleyDB as its key-value storage|Labeled directed multigraph. An edge is a first-class entity with an identity independent of the vertices it connects.The physical model is object-oriented, so two classes are used to store the vertices and nodes of a base, BaseVertex and BaseEdge, respectively.|

[4][5][6][7][8]


## Key features

| ArangoGraph | Neo4j| AllegroGraph |HyperGraphDB|InfiniteGraph|
|----------------|-------------------|-------------|--------|---|
|1. Multimodel database (key-value pairs, graphs and JSON documents)|1. Single-model graph database and does not support any other data models.|1. Multi-model Document (JSON, JSON-LD) and Graph Database (RDF, OWL) |1. This Database mainly to store hypergraph not to generate them|1. Muli-property-graph model|
|2.Fully ACID   |2. It supports full ACID(Atomicity, Consistency, Isolation and Durability) rule |2. Support transactional ACID property.|2. HyperGraphDB is Atomic, Consistent, and Isolated but not Durable|2.Transactions: Fully ACID|
|3. Supports all basic security requirements|3. To ensure the data security neo4j has: Securing extensions, SSL framework, Credentials handling in Neo4j Browser, Security checklist|3. Can be considered as industry’s most secure graph database with triple-level security with security filters |     -      |3. for data security, backup such as online incremental backup and full restore is available|
|4. One declarative querying language for all data-models and supports Join operations    |4. Neo4j supports all basic CRUD operations with procedures that can extend the ability of querying.    |4. Optimized for complex semantic queries such as Geospatial, social networking and temporal. FedShard™ Speeds Complex Queries|4. They support three types of queries: graph traversals, predicate matching, and pattern matching over graph structures. Traversals are deﬁned in terms of iterator APIs|4. Traverser and graph navigation API, predicate language qualification, path pattern matching|
[4][5][6][7][8][9]



In the paper written by Diogo Fernandes and Jorge Bernardino. Graph databases comparison:  AllegroGraph, ArangoDB, InfiniteGraph, neo4j, and OrientDB, each of the databases were compared on the basis of the most crucial features that need to be considered. The features were as follows:

* **Flexible Schema:** to be able to add, delete, and alter new nodes, vertices, edges with ease.

* **Query Language:** language to query the nodes


* **Sharding:** a large dataset can be broken up and
distributed across a number of (typically
replicated) shards; 


* **Backups:** Functions for performing data backup and restoring the data in case of loss.

* **Multimodel:** support more than one database model.(graph, document, key-value)


* **Multi Architecture:** Structural decision differs depending on which graph database we choose.


* **Scalability** adapt easily to growing performance and storage need

* **Cloud Ready:** designed to work on cloud.


In the research paper, Five Likert scales from O to 4 are used to evaluate each database in which 4 means that the feature is fully implemented, 1 means the feature is underdeveloped and 0 means the feature is unavailable.

Great: 4 points; Good: 3 points; Average/Normal: 2
points; Bad: 1 point; Does not support: 0 points. 

![1](https://user-images.githubusercontent.com/25837077/104062848-7f574900-51fb-11eb-8b30-4a600f5bfae0.PNG)


Through the analysis, Neo4j came out as one of the best options to choose for graph database as the most important features like Query language, flexible schema, and backup was well implemented. Neo4j is simple and has a powerful query language. 

One of the major drawbacks of Neo4j was that it is a single-model graph database and doesn't support sharding. Neo4j also have some limitation on the number of nodes, relationship and properties.[2]

### Functionality restriction

1. Most commercial graph databases do not have a declarative query interface which ultimately means the graph database lacks query optimization abilities.
2. Most graph database does not have distributed data management which means the functionality to partition and distribute data in networks is not supported
3. Often graph model is restricted as possibilities of data schema and constraints definition are restricted resulting in data inconsistencies
4. They support a procedure which sequentially writes data from multiple buffers to a single data stream or reads data from a data stream to multiple buffers ie. most database does not support horizontal scaling

### Other limitation
1. In most graph databases, It is difficult to efficiently extract a graph from non-graph data stores.
2. Since most real-world graphs are very dynamic and generate large volumes of data at a rapid rate, it is challenging to store the historical trace compactly and efficiently execute the queries at the same time.
3. The low latency query execution is more prioritized in current graph databases over high-throughput data analytics.
4. Parallelisation is crucial in the context of big graphs so that the data can be handled efficiently by one server however only few graph databases have proper implementation of parallelization.
5. Graph databases are inefficient if the graph datasets to query are heterogeneity, incompleteness, and inconsistency.
Most graph databases lack GUI  to quickly add new nodes, set labels, set properties and relationships with a click.


### Resources

1. Renzo  Angles.   A  comparison  of  current  graph  database  models.  _ In 2012 IEEE 28th International Conference on Data Engineering Workshop._ IEEE,apr2012.https://www.researchgate.net/publication/261076480_A_Comparison_of_Current_Graph_Database_Models
2. Diogo Fernandes and Jorge Bernardino. Graph databases comparison:  Alle-groGraph, ArangoDB, InfiniteGraph, neo4j, and OrientDB.  In _Proceedings of the 7th International Conference on Data Science, Technology and Appli-cations_. SCITEPRESS - Science and Technology Publications, 2018. https://www.scitepress.org/Papers/2018/69102/69102.pdf
3.  Deepak Sigh Rawat and Navneet Kumar Kashyap. Graph Database: A complete GDBMS S.urvey. _IJIRST –International Journal for Innovative Research in Science & Technology_. May 2017 (online).http://www.ijirst.org/articles/IJIRSTV3I12047.pdf
4. "AllegroGraph," https://allegrograph.com/products/allegrograph/.
5. "ArangoDB," https://www.arangodb.com/features-may-2018/
6. “Infinitegraph,” http://infinitegraph.com/.
7. “Neo4j,” http://neo4j.org/.
8. “HyperGraphDB,” http://www.hypergraphdb.org/.
9. B. Iordanov, “Hypergraphdb: a generalized graph database,” in Proceedings of the 2010 international conference on Web-age information management (WAIM). Springer-Verlag, 2010, pp. 25–36.
  

