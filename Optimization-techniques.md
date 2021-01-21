# Optimization techniques:
The major part of query optimization techniques in graph databases, and particularly those studied
in this section, are previously applied in traditional databases. The interest of studying them here
is to focus on the specificities of applying these techniques in graph databases and to describe the
new ones of them like graph sketching.


## 1: Data Distribution:
This technique consists of partitioning data over several servers when it is infeasible to query and
store them on a single site. The aim is to improve query response time and to minimize the data
storage cost. Distribution has been extensively studied in traditional databases and often known as
data replication

Graph databases are characterized by real-time data ingest, which make their schema dynamic,
and real-time querying. In addition, most queries in graph databases traverse edges to fetch
neighbor's information. For these reasons and because of the large size of graphs, the problem of
optimally partitioning a graph into equal-sized or equal-weighted partitions while minimizing the
edges cut is NP-Hard. Consequently, graph partition techniques should found a good compromise
between reducing server communication cost, which is defined in most cases by the number of
edge-cuts and reducing server-processing loads.
To do this, the studied works have applied different approaches that diverge in:

* The number of steps of the partition algorithm.
* The criteria used to partition
* Update of the partition
* Storage of auxiliary data
* Replication

To construct partitions, most of the studied approaches are based on the community structure to
group the graph nodes. The community contains nodes and their neighbors. The aim is to reduce the
edge-cut load. This concept imposes that all the neighbors of a
vertex "v" should be replicated locally in the same partition. Although this grantee the local
sematic, reduce edge-cut load. But it also increases the update load because of the high number of
replicated data. This constraint introduced a novel
parameter called **fairness requirement** which is characterized by a threshold &  "t ≤ 1" which means for
each vertex we require that at least a "t" fraction of its neighbors be present locally in the same
partition. This fairness criterion is verified at the end of each repartitioning iteration. The approach
begins with an initial partitioning based on a hash function. Then it calibrates the
result partitions by grouping together nodes having the same access pattern. Access pattern means
whether the read frequency of a vertex "v" is low or not. Moreover, the access pattern tells us about
the rate of reading queries that ask both "v"  and its neighbors. The access pattern is used by the system
to assign, for each partition, update policy i.e. either up-to-date or lazy. The aim is to reduce
the partitioning cost.

The use of natural community structure to partition dynamic graph was also applied in some other ways.
The partitioning approach presented according to one of the schemes, start with initial partitions created by a hash function.
Then the incremental partitioning is done by the migration of vertices from source partitions to
receiver ones. At each iteration, every vertex "v" should decide to migrate to a partition
containing some of its neighbors or to remain in the current partition. But, in order to maintain a
balanced load of servers, "v"  must stay in the current partition if this later contains some of the "v"
neighbors. 

In some other methodology, the researchers propose a multi-level label propagation (MLP) method for graph
partitioning. Label propagation (LP), which was originally proposed for community detection in
social networks, is an iterative process. After assigning a unique label id to each vertex, the
process updates the vertex label iteratively. In each iteration, a vertex takes the label that is
prevalent in its neighborhood as its own label. The process terminates when labels no longer
change. As a result, vertices that have the same label belong to the same partition.

## 2: Query decomposition and incremental processing:

There is no much work in query decomposition and incremental processing in dynamic graph
area. Moreover, incremental processing and query decomposition are mainly devoted for graph
pattern matching. Incremental processing is used as a technique to avoid running
complex queries from scratchon large graphs whenever they launched or the data graphs is
updated.The aim is to minimize unnecessary recompilation and improve response time. With each
new update on the data graph, the process of incremental processing checks to see if there are new
results to the designed queries. In the context of continuous queries, it notifies the listener when
there are new results forits queries. Otherwise,it plays the role of pre-processer for the
queries.The main idea of query decomposition technique is to split the original graph query into
subgraph ones. After finding matches for these subqueries, the process return up to assembly the
sub-results. Query decomposition and incremental processing are complementary techniques.

**Incremental algorithms** for graph pattern matching and discusses their complexities.A decomposition
based algorithm for searching a large static graph in a distributed environment splits any
matching query into a set of subquery graphs that can be efficiently processed via in-memory
graph exploration. The decomposition is well performed in order to avoid expensive join
operations when merging sub-results. Another advantage of this approach is that graph indexes
are unused which minimizes server loads.




[Reference to the source](http://www.ttcenter.ir/ArticleFiles/ENARTICLE/3428.pdf)