### Installing APOC for use with your graph(s):
If you are using Neo4j Desktop, you must add the APOC library to the database server you are using.

Here are the steps for adding the APOC library to your database server in Neo4j Desktop:

* Stop the database server.

* For the project, you are working with, select "+" in the Add Plugin panel.

* Select APOC to install.

* Close the install panel.

* Start the database server.

#### Confirming APOC is available: 
You can confirm in Neo4j Browser that you have APOC available by executing this code:


>       CALL dbms.procedures()
>       YIELD name WHERE name STARTS WITH "apoc"
>       RETURN name

#### Using APOC to clear the graph:
When you are developing code to import data, you may have several attempts to perform the import correctly. Rather than creating a new database for each attempt, you can completely clear the database of all constraints, indexes, nodes, and relationships.

Here is one way that you can clear the database:

>     // Delete all constraints and indexes
>     CALL apoc.schema.assert({},{},true);
>     // Delete all nodes and relationships
>     CALL apoc.periodic.iterate(
>       'MATCH (n) RETURN n',
>       'DETACH DELETE n',
>       { batchSize:500 })

### Using APOC during import:
One benefit of using APOC for loading data into the graph is that it can sometimes be faster than LOAD CSV. In addition, APOC has some procedures that are helpful during the load, one of which is to control conditional processing. And as you have already learned, with APOC, you can load large datasets that will fail if using "LOAD CSV" or even ":auto USING PERIODIC COMMIT LOAD CSV".

Just as you inspect the data, determine if data needs to be transformed, and create uniqueness constraints before the import with "LOAD CSV", you must do the same when using APOC for the import.

### Using APOC for conditional processing
We used LOAD CSV to load Movie and Person data into the graph and then use the additional CSV files to create the relationships between the nodes. Those files represented normalized data where each file basically represents a relational table.

If the CSV files are large, making multiple passes might not be ideal if you have load time constraints. A better option might be to:

1. Make a pass through the file to load the Movie nodes, collect the person data, and then add the Person nodes from the collection.

2. Use the person data to create relationships based upon the personType field. 

#### Create Nodes:

Assuming that we will use the second option for importing the data and we have created the uniqueness constraints as before, here is the Cypher code to create the Person and Movie nodes:

>     CREATE CONSTRAINT UniqueMovieIdConstraint ON (m:Movie) ASSERT m.id IS UNIQUE;
>     CREATE CONSTRAINT UniquePersonIdConstraint ON (p:Person) ASSERT p.id IS UNIQUE;
>     // import the people and movie data (partial; no relationships)
>     LOAD CSV WITH HEADERS FROM'https://data.neo4j.com/v4.0-intro-neo4j/movies2.csv' AS row
>     WITH row.movieId as movieId, row.title AS title, row.genres AS genres,
>          toInteger(row.releaseYear) AS releaseYear, toFloat(row.avgVote) AS avgVote,
>          collect({id: row.personId, name:row.name, born: toInteger(row.birthYear),
>             died: toInteger(row.deathYear),personType: row.personType,
>             roles: split(coalesce(row.characters,""),':')}) AS personData
>     MERGE (m:Movie {id:movieId})
>        ON CREATE SET m.title=title, m.avgVote=avgVote,
>           m.releaseYear=releaseYear, m.genres=split(genres,":")
>     WITH *
>     UNWIND personData AS person
>     MERGE (p:Person {id: person.id})
>        ON CREATE SET p.name = person.name, p.born = person.born, p.died = person.died


#### Create Nodes + Relationships:

>     LOAD CSV WITH HEADERS FROM'https://data.neo4j.com/v4.0-intro-neo4j/movies2.csv' AS row
>     WITH row.movieId as movieId, row.title AS title, row.genres AS genres,
>          toInteger(row.releaseYear) AS releaseYear, toFloat(row.avgVote) AS avgVote,
>          collect({id: row.personId, name:row.name, born: toInteger(row.birthYear),
>                 died: toInteger(row.deathYear),personType: row.personType,
>                 roles: split(coalesce(row.characters,""),':')}) AS people
>     MERGE (m:Movie {id:movieId})
>        ON CREATE SET m.title=title, m.avgVote=avgVote,
>           m.releaseYear=releaseYear, m.genres=split(genres,":")
>     WITH *
>     UNWIND people AS person
>     MERGE (p:Person {id: person.id})
>        ON CREATE SET p.name = person.name, p.born = person.born, p.died = person.died
>     // continue processing and use the personType to create the relationships
>     WITH  m, person, p
>     CALL apoc.do.when(person.personType = 'ACTOR',
>          "MERGE (p)-[:ACTED_IN {roles: person.roles}]->(m)
>                     ON CREATE SET p:Actor",
>          "MERGE (p)-[:DIRECTED]->(m)
>              ON CREATE SET p:Director",
>          {m:m, p:p, person:person}) YIELD value
>     RETURN count(*)  // cannot end query with this type of APOC call

After the Movie and Person nodes are created, we use the reference to them to create the relationships between them. The first argument to "apoc.do.when()" is the data that is tested. The second argument is the Cypher code to execute if the test returns true. The third argument is the Cypher code to execute if the test returns false. The last argument is the object that describes the mapping of variables both outside of the call and inside the call. For simplicity, we specify the same values. Certain apoc calls cannot end a Cypher query so we place a RETURN count(*) at the end.

### Using APOC to import from CSV:
If you cannot load the CSV file with "LOAD CSV" or ":auto USING PERIODIC COMMIT LOAD CSV", another option is to use APOC for the import. You use "apoc.periodic.iterate()" procedure to load large datasets.

Here is an example with an empty database, but with the constraints defined for the Person.id and Movie.id properties:

>     CALL apoc.periodic.iterate(CALL apoc.load.csv('https://data.neo4j.com/v4.0-intro-neo4j/movies2.csv' )
>      YIELD map AS row RETURN row,
>      WITH row.movieId as movieId, row.title AS title, row.genres AS genres,
>           toInteger(row.releaseYear) AS releaseYear, toFloat(row.avgVote) AS avgVote,
>           collect({id: row.personId, name:row.name, born: toInteger(row.birthYear),
>           died: toInteger(row.deathYear),personType: row.personType,
>           roles: split(coalesce(row.characters,''),':')}) AS people
>      MERGE (m:Movie {id:movieId})
>         ON CREATE SET m.title=title, m.avgVote=avgVote,
>            m.releaseYear=releaseYear, m.genres=split(genres,':')
>      WITH *
>      UNWIND people AS person
>      MERGE (p:Person {id: person.id})
>      ON CREATE SET p.name = person.name, p.born = person.born, p.died = person.died
>      WITH  m, person, p
>      CALL apoc.do.when(person.personType = 'ACTOR',
>           'MERGE (p)-[:ACTED_IN {roles: person.roles}]->(m)
>                      ON CREATE SET p:Actor',
>           'MERGE (p)-[:DIRECTED]->(m)
>               ON CREATE SET p:Director',
>           {m:m, p:p, person:person}) YIELD value AS value
>            RETURN count(*),
>     {batchSize: 500})


The first argument to "apoc.periodic.iterate()" is the call to "apoc.load.csv()" where we provide the file name and it returns a row. The second argument is the same Cypher code you saw earlier. The only thing that is different is that you must ensure that the code is in double quotes and the Cypher code does not use double-quotes (or visa versa). The final argument is the size of the batch, 500.




