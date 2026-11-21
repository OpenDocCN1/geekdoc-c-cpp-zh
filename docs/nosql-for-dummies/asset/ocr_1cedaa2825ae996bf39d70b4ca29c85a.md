In addition to RDF, there are other related standards in the ecosystem. Here are the standards you need to become familiar with:

+   - SPARQL: Semantic querying language. Triple store equivalent of SQL. Able also to construct new triples and return as a result set. (An example of projection.)
+   - RDF Schema (known as RDFS): RDFS helps define the valid statements allowed for a particular schema.
+   - OWL (the Web Ontology Language): Sometimes referred to as RDFS+. A subset of OWL is commonly used to supplement RDF Schema definitions.
+   - SKOS (Simple Knowledge Organization System): W3C standard recommendation that describes using RDF to manage controlled vocabularies, thesauri, taxonomies, and folksonomies.

These specifications allow you to define not only the data in your database but also the structure within that data and how it’s organized.

You can use a triple store by utilizing a single RDF serialization like N-Triples, and SPARQL to query the information the database contains. It’s good to know about these other specifications, however, when you’re designing ontologies that you share with the outside world.

# # Querying with SPARQL

SPARQL is a recursive acronym that stands for SPARQL Protocol and RDF Query Language. SPARQL uses a variant of the Turtle language to provide a query mechanism on databases that store RDF information.

SPARQL provides several modes of operation:

+   - Select: Returns a set of matching triples from the triple store
+   - Ask: Returns whether a query matches a set of triples
+   - Construct: Creates new triples based on data in the triple store (similar to projection)

These operations can be restricted to portions of the database using a Where clause.

As shown in Listing 19-1, select statements can be very simple. The sample in listing 19-1 returns all triples in the database that match the given expression.