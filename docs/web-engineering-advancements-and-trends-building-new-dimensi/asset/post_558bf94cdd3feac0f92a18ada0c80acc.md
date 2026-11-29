
Figure 6. An example of context-based querying

![](img/cb34da926220bc9a2225f5ac7bf373c8_50_0.png)

## Context-Aware Query Results Representation

The query results back to the VQS according to the schema the SemanticLIFE metastore. Therefore, for the user's information consuming, the results is put into the "context" of the query concerning the VDC's ontology before presenting to the user as depicted in Figure 7.

As described in the figure, the results from the SemanticLIFE metastore are based on the system ontologies; therefore, via the VDC, the query results are contextualized with the VDC's context ontology. Moreover, based on the VDC's ontology, the related information associated to the relationships within its hierarchy is also presented as the recommendation to the user.

Definition 4: A trace is an extended pipeline with the user's annotation and the context applied. Let us call T as a trace and we have: T = {P_r CT_r}_{r=1->n} where T is an n-element ordered set with P_r is the i^th query pipeline and CT_r is the attached i^th context, which is a finite set of m concepts:

$CT = \{C_k\}_{k=1}^m$ where $C_k$ is a concept.

Based on these traces, the users could resume and restore last querying sessions. Moreover the traces could be used as the guidelines for the new querying processes as the recommendations.

Figure 7. The process of returning query results in the VQS

![](img/cb34da926220bc9a2225f5ac7bf373c8_50_1.png)

## SEMANTIC NAVIGATION WITH THE VQS

### VQS Semantic Traces

The traces are to keep tracing on successful querying sessions. VQS keeps traces in form of querying pipelines with annotation and classification, that is, every trace is attached with pipelines, used resources, and annotation of each pipeline.

Based on these traces, the users could resume and restore last querying sessions. Moreover the traces could be used as the guidelines for the new querying processes as the recommendations.

### Context-Aware System Navigation

The VQS is aiming at not only information retrieval aspects, but in inventing a new way of query and processes the query results for the next round. With help of the VQS-UC, VQS-QTs, VQS semantic traces, the feature of system navigation by semantics (semantic navigation) is realized.

Initially, the VQS's user would generate a new query based on the virtual information of the VDC. The user could also select from the commonly used VQL-QTs and customize according the user's interest. After this initial phase, the user enters the process of retrieving information; the system helps the user for the next query formulation. This could be done based on many VQS's features such as the user's querying context, the user's query map, the query patterns in form of the VQL-QTs, as well as the query results, especially the results of the VQL operators which is rich of semantics.

In addition of the semantic traces, the VQS supports the user through the system by navigating source-by-source and concept-by-concept, which would entertain the user by suggestions and offered query patterns associated with the user's querying space (query context and query map).

## THE VQS IMPLEMENTATION

### VQS Workflow

The detailed workflow of the VQS is described in the UML sequence diagram depicted in Figure 8. Here, at first, is a process of fetching metadata from the SemanticLIFE metastore and organized then into the VDC of the VQS as the context ontology.

Figure 8. VQS workflow in its UML sequence diagram

![](img/cb34da926220bc9a2225f5ac7bf373c8_51_0.png)

This process only run once and it would be updated if the ontologies of metastore are changed.

First, as described in the Figure 8 in the phase of query formulation, the user could use the VQL query templates which are predefined query patterns of the VQS. This helps the users in the first steps. The VQL-QTs could be retrieved directly by the user with(out) referring to the selective information of the VDC. Moreover, after the initial phase, the VQL-QTs would be offered automatically based on the user query context.

Next, the VQL queries delivered to the subqueries generation phase are semantically clarified based on the system ontologies. The query refinement is performed semiautomatically. Referring to the VQS services to detect the ambiguities during this phase, the generated subqueries are updated by the user if necessary as a feedback to finalize the execution of the RDF queries. Finally, the query results are again “contextualized” by VQS services before representing to the user.

### The Used Techniques

In the VQS implementation, we have taken the SemanticLIFE architecture as the baseline and inherited the innovative features of the Eclipse platform. We have used the Java open-source frameworks in form of the Semantic Web applications, the ontology engineering, and the Web services.

### The Eclipse Platform

The Eclipse platform gives a technical background not only for developing the basic SemanticLIFE architecture, but also its modules as plug-ins using Eclipse PDE. In the development of the VQS and its components, the help of PDE, RCP, and SWT is very valuable.

### The Semantic Web Framework

The Semantic Web framework is mainly used in our development is the Jena Semantic Web Framework of HP Labs. Jena is a leading Java framework in the area of building Semantic Web applications. Jena provides a programmatic environment for RDF, RDFS, OWL, and SPARQL, and includes a rule-based inference engine. Jena is open source and grown out of work with the HP Labs Semantic Web research*.

With the new releases (since version 2.4), Jena has integrated the Lucene index engine* to provide a powerful full-text searching feature for the SPARQL query language. This help to increase the precision in searching documents in the SemanticLIFE framework.

### The Ontology Mapping Framework

MAFRA is a conceptual description of the ontology mapping process. Ontology mapping is the process where semantic relations are defined between two ontologies at the conceptual level which in turn are applied at data level transforming source ontology instances into target ontology instances.

The MAFRA toolkit* implements a specific architecture for MAFRA. The architecture of the system is based on the notion of service which represents not only the system transformation capabilities, but also the expertise in the manipulation of specific semantic relations.

### The Web Services Framework

Finally, for the backbone of the whole system, which connects the services extensions offered and invokes the services or related tasks, the Apache Web Services frameworks have been used in our SemanticLIFE development. The VQS service development inherits from the baseline system for its service extension development.

Figure 9. The declaration of the query execution plug-in

![](img/cb34da926220bc9a2225f5ac7bf373c8_53_0.png)

Figure 10. The declaration of the VQS components plug-in

![](img/cb34da926220bc9a2225f5ac7bf373c8_53_1.png)

### The XML Parser

A XML parser is an essential part in our approach and development. Our VQL queries, VQL query templates, query pipelines, and traces are coded in XML-format. With the enhanced features, we choose DOM4J as our XML parser in the VQS development.

### The VQS Plug-ins

The VQS implementation has been developed with three plug-ins: the core query execution unit, the VQS components, and the VQS query GUI plug-ins.

### Query Execution Plug-In

This plug-in is the lowest component in the VQS architecture as it works directly with the backend database. The query execution unit contains internal service extensions such as the query execution, the query results transformation (e.g., transforming the query results to the specific format such as XML, JSON, RDF graphs, or formatted text), and an aggregated query invocation that consists of the query execution and results transformations. The declaration of this plug-in into the SemanticLIFE master service is shown in the Figure 9.

Figure 11. The declaration of the query interface plug-in

![](img/cb34da926220bc9a2225f5ac7bf373c8_54_0.png)

### VQS Components Plug-In

This plug-in is the main implementation of our query system which contains the main features of the VQS. The services are mostly for internal use of the VQS querying process; however, some service extensions are offered to other external uses such as getting the “virtual” information, retrieving the VQS-UC, executing VQI queries, and getting the VQL-QT(s). The declaration of the VQS components plug-in into the SemanticLIFE framework is shown in Figure 10.

### VQS User Interface Plug-In

This plug-in is the top layer in the VQS architecture as it works interactively with the SemanticLIFE’s users. The query interface plug-in consists of functional windows (views) built on Eclipse RCP ViewParts and SWT widgets. These components are then organized in a separate Eclipse perspective associated with the main SemanticLIFE perspective. The declaration of the query interface plug-in into the “backbone” of the SemanticLIFE framework is shown in the Figure 11.

With the above declarations, each plug-in needs an interface to “plug” (register) into the SemanticLIFE plug-in infrastructure so that when the main application runs, all registered plug-ins will automatically be loaded.

### The Virtual Data Component

As mentioned in the previous section, the VDC contains the virtual information stored in a context ontology. The context ontology can be customized by the usage of the system and the user. For
