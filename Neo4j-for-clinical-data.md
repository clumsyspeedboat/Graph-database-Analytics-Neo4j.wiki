# Neo4j And Cypher

Clinical data have thousands of instances and all instances can have complex relationships among them therefore it can be challenging to model, efficiently store, and manage clinical data. Clinical data incorporates information on patients, their diagnosis, treatment, prescription drugs, laboratory tests, administrative information, and the list can go on. 

For normal databases like relational databases, querying clinical data can be time-consuming and resource expensive, therefore, Graph databases can be considered as the technology that is most appropriate to deal with clinical data. Graphs are the most intuitive structures for modeling objects and their connection, that is why they are frequently used in the field of biology to represent metabolic networks, protein-protein interaction networks, and gene maps. The ability of graph databases to store data in an exact manner as they can be depicted in a graph structure by storing data and linking them directly by storing their relationship as well makes Graph database suitable for heavily interconnected data such as meta-protein data.

## Introduction to Neo4j
Neo4j is a powerful graph database tool that not only focuses on data but also its relationships. Neo4j has native graph storage and processing and is an ACID-compliant transactional database. In contrast to a traditional database that stores data in rows and columns, Neo4j stores data as well as their relationship, therefore, omits the extra step of computing the connection between data in query time making it several times faster than a traditional database.

With Neo4j, we can map, store, and traverse networks of highly connected data to find unexplored contexts and hidden relationships. Also, Neo4j makes it possible for us to create and maintain the database in a logical fashion. Here, the Whiteboard model is the physical model (i.e the data is stored in the same way as the model represents). Nodes and properties can be easily removed or added and its speed, agility give it an extra edge over all the other databases currently available.


## Use Cases of Neo4j
* Data management
* Fraud Detection
* Graph-based search
* Networking and IT operation
* Identity and Access Management.


## Cypher Query Language

Neo4j uses Cypher as its standard query language which is optimized for graphs. Cypher is simple yet a very powerful querying language which allows us to interpret intensely complicated database to be expressed quite easily and efficiently. Cypher is a declarative query language and was inspired by a number of different approaches such as SQL, SPARQL, Pythons, etc. 

Just like how our brain works by recognizing various patterns, Cypher is designed to identify patterns in data making it a logical language to learn. Cypher demonstrates what to retrieve and do not dwell upon the internal procedure of how retrieval is done. This makes Cypher queries much simpler and easier to write in compared to the SQL JOINs which are computationally expensive.

## Cypher Syntax
Cypher is descriptive as it can explain visual patterns in graphs using ASCII-Art syntax. The general syntax for Cypher can be easily mapped with the English language structures as shown in figure 1.1. making it self-explanatory and human-readable.

![cypher](https://user-images.githubusercontent.com/25837077/102724478-12454780-4310-11eb-8e1e-007b18377e37.PNG)

                     Figure 1.1: Mapping English Language sentences structure to patterns in graphs


The main component of the property graph: Node and Relationship are represented in a similar manner to its visual model shown in figure 1.2.

![cypher 2](https://user-images.githubusercontent.com/25837077/102724616-1f166b00-4311-11eb-82e6-494a8fa38a32.PNG)

                    Figure 1.2: Visual representation of node and relationship

Nodes are always in closed inside round brackets to make them look comparable to the circle which is the visual representation of the node. For example in figure 1.2 Student, Project, Supervisor, and University are nodes

**Nodes constitute of:**

* **Node variable** is similar to a variable in a programming language. We can use variable later to reference the node while querying.
* **Node labels**  are used to group similar nodes together by roles and types.
* **Node properties** are in name-value pair and are required to provide additional information to our nodes.

![cypher3](https://user-images.githubusercontent.com/25837077/102724681-892f1000-4311-11eb-9ce4-d0f799c3b772.PNG)

                     Figure 1.3: Node variable, label, and property
