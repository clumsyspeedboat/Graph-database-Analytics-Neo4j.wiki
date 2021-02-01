# Welcome to the Graph-database-Analytics-Neo4j- wiki!

![Mindmap_Graph Analytic](https://user-images.githubusercontent.com/57228346/106403102-2a3ed980-642d-11eb-97bc-741f3a7f8ec8.png)

## Work Packages:

### WP 1: Survey on state of the art in graph acceleration
As a first task to investigate the field, we conduct a structured literature review on the state of the art in graph databases and their application to biological and clinical use cases. Important dimensions for the survey are storage schemes and systems for graph-shaped data, available operational and analytical operators, as well as hardware-related optimizations.
To get a comprehensive set of optimizations, we will further integrate related work and optimizations from other fields, such as relational database systems, NoSQL systems and graph theory

### WP 2: Advanced techniques for operational graph algorithms
The second direction tackles an important graph database problem: efficient data manipulations in graphs. Due to their rather small changes touching a lot of data structures, insertions, updates, and deletes do not scale well for graph databases – a fact that is already known from relational systems.
We intend to apply their approach (among others) to graph databases and investigate its performance impact. Furthermore, batch processing is a suitable approach for incorporating GPUs into the processing. However, the realistic potential of co-processor usage needs to be investigated in this work package. In summary, the result of this work package is a catalogue of optimizations and adapted operators for co-processor-accelerated data manipulations.

### WP 3: Acceleration of graph analyses
Graph analytics – especially in the field of clinical diagnosis – comprises many traversal patterns. However, the interdependencies and common operations in those patterns have not been explored to their full extent, yet. For example, a representative traversal pattern to be optimized is to query the connection of a certain signalling protein measured in a patient to an entire signalling path of disease.  
While data partitioning will cluster commonly used nodes and edges and, thus, reduce data cache misses, a fused operator will reduce instruction cache misses. To further optimize commonly used tasks and to exploit the symbiosis of data partitioning and operator fusion, outsourcing of common queried data and operators to a co-processor will ultimately accelerate such workloads. The results of this work package are a set of suitable optimizations for graph analyses (i.e., data partitioning, operator fusion, co-processor acceleration).
