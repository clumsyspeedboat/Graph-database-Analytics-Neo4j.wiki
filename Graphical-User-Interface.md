A convenient Graphical User Interface, with the possibility of building a graph database using **"drag & drop"** feature, is essential in bridging the gap between the usability of graph databases and the inability of several domain experts to utilise the features of a graph database through the query languages available. There are three possible ways in which these interfaces exist

* Built-in tools of the parent database system
* A third-party application, tool or plugin which
  * Can not connect to the User Interface directly
  * Can be directly interfaced to any Graph Database System to interact with stored data

We provide a thorough overview of the Graphical User Interface in the following table  

| Graph Database Systems |                                                                            Built-in GUI                                                                           |     Drag & Drop    |
|:----------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------:|
|      AllegroGraph      |  [AllegroGraph WebView](https://franz.com/agraph/support/documentation/current/agwebview.html) <br>  [Gruff](https://allegrograph.com/new-gruff-v7-4-now-available/) | :heavy_check_mark: |
|     Amazon Neptune     |             [Neptune Workbench](https://aws.amazon.com/about-aws/whats-new/2020/08/amazon-neptune-announces-graph-visualization-in-neptune-workbench/)            |          -         |
|        ArangoDB        | [Graph Viewer](https://www.arangodb.com/learn/first-day/web-ui/)                                                                                                  |          -         |
|     Hyper Graph DB     |        -                                                                                                                                                           |          -         |
|      InfiniteGraph     | [InfiniteGraph Visualizer](https://www.dataversity.net/taking-a-look-at-version-2-1-of-objectivitys-infinitegraph/)                                             |          -         |
|        OrientDB        | [OrientDB Studio](https://orientdb.com/docs/3.0.x/studio/)                                                                                                        |            :heavy_check_mark:        |
|       TigerGraph       | [TigerGraph Studio](https://www.tigergraph.com/graphstudio/)                                                                                                      |            :heavy_check_mark:        |
|          Neo4j         |  several                                                                                                                                                                 |            :heavy_check_mark:        |

***
## Graphical User Interfaces in Neo4j
* **Embeddable Tools with built-in Neo4j connections**
  1. Neovis.js
  2. Popoto.js
* **Embeddable Libraries without direct Neo4j connection**
  1. D3.js
  2. Vis.js
  3. Sigma.js
  4. Vivagraph.js
  5. Cytoscape.js
* **Standalone Product Tools**
  1. Bloom by Neo4j
  2. GraphXR by Kineviz
  3. yFiles by yWorks
  4. Linkurious Enterprise by Linkurious
  5. Graphistry by Graphistry
  6. Graphlytic by Graphlytic

_source: "Graph Visualization Tools", neo4j, https://neo4j.com/developer/tools-graph-visualization/_ 

The abundance of tools & libraries available in Neo4j, both built-in & external based on JavaScript, gives it quite the upper-hand in terms of flexibility, ease-of-visualization and adaptability. While most of the GUI tools does provide basic support of visualising queries and hover & move around the resulting nodes & edges, some rare ones do provide the extensive functionality of building a whole database from scratch using just the drag & drop feature, examples being 

## TigerGraph Studio
Built-in GUI for TigerGraph Database

## Arrow Tool 
Tool which can form nodes and edges using drag & drop builder and can export corresponding cypher code. http://www.apcjones.com/arrows/

![Arrow tool](https://user-images.githubusercontent.com/57228346/105695928-f0d50e00-5f02-11eb-8664-132d2ec3a790.PNG)

Cypher Code : 

```
CREATE 
  (`1` :`Water Vessel` {name:"Titanic"}) ,
  (`2` :Passenger {name:'Jack Dawson'}) ,
  (`3` :Passenger {name:'Rose DeWitt Bukater'}) ,
  (`4` :Passenger ) ,
  (`1`)-[:`Carried` ]->(`2`),
  (`1`)-[:`Carried` ]->(`3`),
  (`2`)-[:``Made Sketch Of`` ]->(`4`)
```
## Arrows 
https://arrows.app/

![Arrows](https://user-images.githubusercontent.com/57228346/105695939-f3376800-5f02-11eb-88ad-13fba7871de1.PNG)

Cypher Code : 

```
MATCH path0 = (:`species: Homo Sapien`)-[:affected by]->(:`type: flu`)-[:is spread by]->(:`species: Stupid Sapiens`)
RETURN path0
```