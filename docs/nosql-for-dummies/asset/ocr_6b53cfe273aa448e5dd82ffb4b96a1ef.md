Every graph store is a triple store because both share the same concepts. However, not every triple store is a graph store because of the queries that each can process.

A triple store typically answers queries for facts. Listing 19-1 shows a simple query (based on the graph in Figure 19-2) to return all facts about the first ten subjects of type person.

# Listing 19-1: Simple SPARQL Query

```
SELECT ?s ?p ?o WHERE {
  ?s rdf:type :person .
  ?s ?p ?o .
} LIMIT 10
```

In a more complex example, you may look for subjects who are related to other subjects through several relationships across the graph, as illustrated in Listing 19-2.

# Listing 19-2: Complex SPARQL Query

```
SELECT ?a WHERE {
  ?a rdf:type :person .
  ?a :knows ?a2 .
  ?a2 rdf:type :person .
  ?a2 :likes :cheese .
} LIMIT 10
```

In Listing 19-2, you aren't looking for a directly related subject but for one separated by a single hop (that is, a query on an object related to another object) through another vertex, or relationship, in the graph. In Listing 19-2, you're asking for a list of the first ten people who know someone who likes cheese.

These examples SPARQL queries share one thing in common: They return a list of triples as the result of the operation. They are queries for data itself, not queries about the state of the relationships between subjects, the size of a graph, or the degree of separation between subjects in a graph.

# Graph queries

A graph store provides the ability to discover information about the relationships too, and are also concerned with the mathematical relationships between vertices.