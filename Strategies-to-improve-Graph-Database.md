# Strategies to Improve Graph Database

Though the strength of graph databases such as performance, efficiency and scalability has made graph databases a needed tool to deal with interconnected data such as social networking ,BioInformatic, some inadequacy in graph databases has come as a hindrance in its way of completely replacing traditional databases.
Problems like lack of standard querying language, incapability to efficiently represent all desired operations while representing data 
derived from relational models and fewer qualified developers in the job market than the SQL developers have proven to be a huge limitation to obtain a state of art in graph databases.

According to the paper written by Andrey Gubichev on Query Processing and Optimization in Graph Databases, the problem related to the graph databases can be broadly classified into two classes.

**First-class** problem is concerned with:
* How to store and index graphs efficiently?
* How to support declarative query and transaction?
* How to efficiently perform Data cleaning, Data Integration and how to utilize the modern hardware trends etc.

**Second-class **(Graph analytics) problem deals with:
* how to support a specific graph algorithm over a very large graph.

## Some existing issues that also need to be considered are listed below.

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


## So what can be done to Improve the Graph database?

Though Graph database outperforms traditional database in Big Data analysis there is still room for improvement when it comes to optimization of a graph database. 










# Sources
1. Pokorný, J.
Graph Databases: Their Power and Limitations 
Computer Information Systems and Industrial Management, Springer International Publishing, 2015, 58-69 https://www.researchgate.net/publication/297735790_Graph_Databases_Their_Power_and_Limitations

2.Gubichev, A.
Query Processing and Optimization in Graph Databases 
2015. https://www.semanticscholar.org/paper/Query-Processing-and-Optimization-in-Graph-Gubichev/575c8ee3782f37dd0e7df8b9f3161ae3e7783b1c

