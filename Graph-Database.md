# Graph Database Management Systems

## Introduction 

The changing requirements of the current applications domains which traditional database failed to cover lead to the development of new database technologies such as Graph Databases. Just like its name suggests, the Graph database stores the data as well as its relation in a graph-like structure which makes traversing highly connected and complex data faster and easier.

Projects, where the importance of relations is equal to or more than the entities such as Biology, Web mining, Semantic web resulted in Graph databases to flourish and gave rise to numerous powerful Graph databases technology that is currently available in the market.

### Current leading Graph Databases

**ArangoDB** is a fully managed graph, multimodel database (key-value pairs, graphs, and JSON documents) that can be accessed with one declarative query language - AQL.  We can build high-performance applications and scale horizontally using all three data models to their full extent. 

**Neo4j** is the leading Graph databases that use Cypher as its Quering language. It implements an Object-oriented API, includes NEO4j BLoom for visual exploration, APOC procedures, and graph analytic algorithm libraries to extend the functionalities of Cypher.

**AllegroGraph** is a multimodel graph technology  (employs a combination of document and graph technologies)with an elevated performance for highly complex and distributed data. AllegroGraph uses efficient memory management in combination with disköbased storage and supports JSON, SPARQL, prolog rules for numerous client applications.

****HyperGraphDB**** is a general-purpose, open-source based on directed Hypergraphs. It is useful for modeling data for Knowledge management, AI, and bio-informatic projects and also can be used as an embedded object-oriented database for Java projects of all sizes.


### Motivation
To determine the most suitable graph database to be for the clinical knowledge graph it is crucial to know the key features, advantages, disadvantages, system requirements of the current Graph databases as well as technology related to it.


### Comparison of Graph Database Models

#### Based on whether a graph database implements database language, API, and GUI.
Unlike traditional databases, graph database does not have a standard querying language therefore each graph databases offers their own query language. For data operation and manipulation graph databases usually provide APIs.


| Graph Database | Querying language | API |GUI |
|----------------|-------------------|-----|----|
|ArangoGraph|✓|✓|✓|
|Neo4j|✓|✓|-|
|AllegroGraph |✓|✓|✓|
|HyperGraphDB|✓|✓|-|