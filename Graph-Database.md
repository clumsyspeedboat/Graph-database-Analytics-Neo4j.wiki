# Graph Database Management Systems

## Introduction 

The limitation of the traditional database is getting more vivid while dealing with complex data such as Clinical data which has thousands of instances and complex relationships among them. Such associative data requires complex queries to retrieve precise and in-depth information which can be resource expensive and time-consuming.

In addition, Traditional databases such as relational databases fail to cover the changing requirements of the current application domain which demands flexibility and high performance as a basic requirement to be incorporated in the database management tools.

To cope with new projects especially where the relations are as important as the entities, the development of new database technology named Graph Database began which ultimately resulted in numerous powerful graph databases to be available in the market today.


# Graph Database Technologies


Just like its name suggests, the Graph database stores the data as well as its relation in a graph-like structure which makes traversing highly connected and complex data faster and easier. Depending upon our application and requisite, there are plenty of graph databases we can choose from, with their own specialty and key features.


## Top Graph databases according to the internet search
ArangoDB, Neo4J,OrientDB,AllegroGraph,Amazon Neptune, DataStax, HyperGraphDB,InfiniteGraph,sones,Filament, Titan, GraphDB


In the upcoming section, we will be listing out the most frequently used and unique graph databases and compare them as well.

**ArangoDB**: It is a fully managed graph, multi-model database (key-value pairs, graphs, and JSON documents) that can be accessed with one declarative query language - AQL.  All three data models can be utilized and can be horizontally scaled to build highly efficient applications. [1]

**Neo4j**: Often considered as the leading Graph databases, Neo4j is Java implemented and open-sourced database specifically built to handle linked data that use Cypher as its Quering language. It implements an Object-oriented API, has Neo4j BLoom for visual exploration, APOC procedures, and graph analytic algorithm libraries to extend the functionalities of Cypher.[2]

**AllegroGraph**: AllegroGraph is a multimodel graph technology (employs a combination of document and graph technologies)with an elevated performance for highly complex and distributed data. Billions of nodes can be effectively handled by AllegroGraph using efficient memory management that has been combined with disk-based storage.[3]

**HyperGraphDB**: It is a general-purpose, open-source graph database based on generalized Hypergraphs that effectively deal with complex and Large scale knowledge representation applications. [4]

**OrientDB**: OrientDB is a distributed, multi-model graph database that with combined the benefits of graph model and document model to give a highly scalable, top-performing operational database.[5]


**Amazon Neptune**: A fully managed graph database that is fast, reliable, and highly secure and simplifies the process of building and running applications with highly connected dataset.[6]


**InfiniteGraph**: It is a distributed graph database that is implemented in Java with core in c++ usually utilized in areas such as network management, healthcare, cybersecurity, Bioinformatics, and social networking.[7]


**TigerGraph**: TigerGraph is the self-proclaimed most scalable Graph Database for enterprises, that is was built for real-time big graph and designed to cope with a massive amount of data and supply real-time analytics. It is based on a Native parallel graph which overcomes the limitations of a general native graph by enabling faster data loading, faster execution of the graph algorithm as well as the real-time capability for streaming updates and insertion. [8]

## Motivation
To determine the most suitable graph database to be for the clinical knowledge graph it is crucial to compare the databases based on the sets of common features in them. We will also be considering the key features of the respective graph databases.


## Comparision of Graph Database Models

### Based on whether a graph database implements database language, API.
Unlike traditional databases, graph database does not have a standard querying language therefore each graph databases offers their own query language. For data operation and manipulation graph databases usually provide APIs.


| Graph Database | Querying language | API|
|----------------|-------------------|-----|
|ArangoDB|AQL|JAVA|
|Neo4j|Cypher|JAVA|
|AllegroGraph |SPARQL|JAVA, Python,Perl, C#|
|OrientDB|SQL or GREMLIN|JAVA|
|Amazon Neptune|SPARQL or GREMLIN|supports open graph APIs|
|HyperGraphDB|SQL styled|JAVA|
|InfiniteGraph|GREMLIN|JAVA(core C++|
|TigerGraph|GSQL|RESTful HTTP/JSON API|




### Based on data storing and support for data storing
To compare the databases from the perspective of data storing, we have considered main memory, external memory, and online backup as well as if the implementation of indexes is supported. Since graph databases deal with a huge amount of data, external memory storage can be considered as the main requirement.


| Graph Database | Main Memory| External Memory |Backup |Indexes|
|----------------|------------|-------------|-------------|--------|
|ArangoDB|✓|✓|✓|✓|
|Neo4j|✓|✓|✓|✓|
|AllegroGraph |✓|✓|✓|✓|
|OrientDB|✓|✓|✓|✓|
|Amazon Neptune|✓|✓|✓|✓|
|HyperGraphDB|✓|✓|Not Enough information|✓|
|InfiniteGraph|-|✓|✓|✓|
|TigerGraph|✓|✓|✓|✓|

[9][15]





### Based on the supported Data model.
Data in a graph database can be model as a property graph, Hypergraph, or as Triple store. In the Property graph model data is maintained as nodes, relations, and properties. What differentiates Property graph model from the simple graph model is that it allows relationships to have properties as well.

Another frequently used data model is the Triple store model which is additionally called as RDF(Resource Description Framework). RDF allows data to be organized in a format named subject-predicate-object. Each element here (Subject, predicate, object) is stored independently as nodes and logically linked.

Some Graph database also stores data as Hypergraphs where the links are often connected to any number of nodes enabling to model data in a more compact manner(reduces the complexity of a representation).[4]



| Graph Database | Data model| Graph type |
|----------------|------------|-------------|
| ArangoDB | Besides key-value store and document store, ArangoDB also supports graph store|Property Graph|
| Neo4j|Neo4j uses a Graph data model and Native graph storage|Property graph|
|AllegroGraph | AllegroGraph is a closed source triplestore that is designed to store Resource Description Framework (RDF) triples, which is a standard format for linked-data|Property Graph, Hypergraph|
|OrientDB|Supports data models in graph, objects, documents as well as key/value|Property Graph|
|Amazon Neptune| Supports graph models and RDF|Property graph|
|HyperGraphDB|Support directed Hypergraph model|Hyphergraph|
|InfiniteGraph|Labeled directed multigraph[https://en.wikipedia.org/wiki/InfiniteGraph]|Property graph|
|TigerGraph|uses a Graph data model and Native graph storage|Property graph|

[1][2][3][4][5][6][7][8]



### Based on support for sharding and if the database is acid compliant.

Sharding is the ability of the database to break the large dataset into smaller parts called shards which are easily manageable and faster. 

| Graph Database | Sharding| ACID-compliant
|----------------|------------|----|
|ArangoDB|Yes|Yes|
|Neo4j|No|Yes|
|AllegroGraph |Yes|Yes|
|OrientDB|Yes|Yes|
|Amazon Neptune|No[17]|Yes|
|HyperGraphDB|Not Enough Information|Not durable[18]|
|InfiniteGraph|No|Yes|
|TigerGraph|Yes [19]|Yes|

[9][10]


## Based on support for Graph Visualization. 

Graph visualization is the ability to visually represent the nodes and edges of the graph, to explore the patterns from a different perspective. To interpreter the data, good visualization is a critical component a graph database should include. The ease of visualizing the graph should also be considered.

| Graph Database | Graph Visualization| 
|----------------|------------|
|ArangoDB|Graph Viewer included[16]|
|Neo4j|Neo4j Bloom included|
|AllegroGraph |Uses Gruff's visualization capability via web browser|
|OrientDB|Offers a graph editor to visualize and edit the graphs or we can use a visual tool such as Gephi[12]|
|Amazon Neptune|Allows visualization of graph using the Neptune Workbench|
|HyperGraphDB|Have to use third party tool to visualize graph|
|InfiniteGraph| We can use Infinitegraph Visualizer[13]  |
|TigerGraph|Visual query Builder and explore graph page |





## Usecase
Generally, graph databases can be used in the area of Social network analysis, recommendation, and fraud detection. Besides the common use-case, each graph database can have specific use cases as well that have been listed below.

| ArangoDB | Neo4j| AllegroGraph |OrientDB|Amazon Neptune|HyperGraphDB|InfiniteGraph|TigerGraph|
|------|----|-----|-----|------|-----|-----|-----|
|Dependency Management, Identity & Access Management, Master Data Management |Artificial Intelligence, Machine learning, Social network analysis|Geospatial, temporal reasoning, |Network/IT operations, Graph search Forensic Analysis| Network security, Knowledge Graphs, Drug Discovery |Natural language processing, Semantic Web Search|Network Management, Cyber Security, Bioinformatics| Customer 360, AI, and machine learning, Real-Time Monitoring, and Control of Dynamic Networks, Internet of Things|

[1][2][3][4][5][6][7][8]

## Conclusion

All graph databases in general provide flexibility and better performance than traditional databases and are built specifically to be scalable and manage highly connected data with great speed. Most graph databases support API to extend the query facility and provide visualization tools for analysis of the graph. Though all the graph databases are driven by the same sense of purpose, the functionality they offer varies to a large extend. Among all the databases we have surveyed, Tigergraph looked promising as not only it supported basic requirements to handle graph data but had its own visualization tool named Visual Query Builder and had a Graphical user interface. GSQL, the query language used in Tigergraph is similar to SQL therefore it reduces the learning curve for the user if they are already familiar with SQL. Just like in InfiniteGraph, the main drawback of Tigergraph was that there are no open-sourced vendors yet.

Neo4j which is the general-purpose Operational Graph database triumphs rest of the database mainly because it is an open-sourced database with a large community actively working to improve the product. Neo4j uses Cypher as its standard query language which is optimized for graphs which describes visual patterns in graph utilizing ASCII-Art syntax making it very intuitive. Neo4j ability to store graph databases as Native graph storage which facilitates the data to be stored in the same manner as it can be represented gives Neo4j an edge against all the other databases. Databases like ArangoDB, OrientDB, and Amazon Neptune give Graph database as a service whereas Neo4j is a Graph Database and is matured and robust. In addition, features like sharding, fault tolerance, replication are available only in the Enterprise version in databases like OirentBD[10]. The only known cons of Neo4j as a graph database are it doesn't support sharding and its performance doesn't scale to Big Graphs.




### Resources

1. "ArangoDB," https://www.arangodb.com/features-may-2018/
2. “Neo4j,” http://neo4j.org/.
3. "AllegroGraph," https://allegrograph.com/products/allegrograph/.
4. Iordanov, “Hypergraphdb: a generalized graph database,” in Proceedings of the 2010 international conference on Web-age information management (WAIM). Springer-Verlag, 2010, pp. 1-4. https://www.researchgate.net/publication/225204980_HyperGraphDB_A_Generalized_Graph_Database
5. "OrientDB" https://orientdb.com/docs/last/index.html <br/>
6. "Amazon Neptune" https://aws.amazon.com/neptune/
7. “Infinitegraph,” http://infinitegraph.com/.
8. Yu Xu, Victor Lee, Mingxi Wu, Gaurav Deshpande, Alin Deutsch. Native Parallel Graphs: The Next Generation of Graph Database for Real-Time Deep Link Analytics, 2018. https://www.tigergraph.com/wp-content/uploads/2018/09/Native-Parallel-Graphs-The-Next-Generation-of-Graph-Database-for-Real-Time-Deep-Link-Analytics.pdf
9. Renzo  Angles.   A  comparison  of  current  graph  database  models. _ In 2012 IEEE 28th International Conference on Data Engineering Workshop._ IEEE,apr2012.https://www.researchgate.net/publication/261076480_A_Comparison_of_Current_Graph_Database_Models
10. Diogo Fernandes and Jorge Bernardino. Graph databases comparison: Alle-groGraph, ArangoDB, InfiniteGraph, neo4j, and OrientDB.  In _Proceedings of the 7th International Conference on Data Science, Technology and Appli-cations_. SCITEPRESS - Science and Technology Publications, 2018. https://www.scitepress.org/Papers/2018/69102/69102.pdf
11. Deepak Sigh Rawat and Navneet Kumar Kashyap. Graph Database: A complete GDBMS S.urvey. _IJIRST –International Journal for Innovative Research in Science & Technology_. May 2017 (online).http://www.ijirst.org/articles/IJIRSTV3I12047.pdf
12. "OrientDB" https://orientdb.com/docs/3.0.x/studio/working-with-data/graph-editor/
13. Infinite Graph. Meaningful Visualization of connected Data. https://www.objectivity.com/meaningful-visualizations-of-connected-data/ <br/>
14. Pokorný, J.Graph Databases: Their Power and Limitations 
Computer Information Systems and Industrial Management, Springer International Publishing, 2015, 58-69 https://www.researchgate.net/publication/297735790_Graph_Databases_Their_Power_and_Limitations
15. "Storage Engines". https://www.arangodb.com/docs/stable/architecture-storage-engines.html
16. ArangoDB Web UI. https://www.arangodb.com/learn/first-day/web-ui/
17. System Properties Comparison Amazon Neptune vs. ArangoDB.https://db-engines.com/en/system/Amazon+Neptune%3BArangoDB
18. Database of Databases. https://dbdb.io/db/hypergraphdb
19. Why Graph Database?.https://www.tigergraph.com/why-graph-databases/#:~:text=TigerGraph%20supports%20transaction%20as%20well,and%20out%20with%20database%20sharding.