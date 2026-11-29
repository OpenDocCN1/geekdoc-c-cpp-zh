
imaging. Let us use a client-server model. Suppose the client is the ground station on earth and the server is this satellite. Suppose there are three software subsystems embedded in this satellite: command and data handling (CD), flight control, and payload control. Each of these software subsystems runs on a different processor. The CD is basically for receiving up-link commands and routing them through constellations to a given satellite and to a given processor. The flight control software is mainly for the attitude determination and attitude control system (ACS). The payload interface processor (PIP) is for controlling the imaging camera and sending images back to client. We illustrate an idea of an adaptive ACS. In the future, this idea can be applied to adaptive PIP software.

In the last section, we included three chapters on Web applications: Scenario driven Decision support system, market economy approach for managing data grids, and interoperability of Web-based Geospatial applications.

Finally, we develop a multilayered framework for linking all new dimensions in information technology and Web engineering as follows:

![](img/cb34da926220bc9a2225f5ac7bf373c8_34_0.png)

## REFERENCES

- Alkhatib, G. (2009). A presentation to the “Workshop on Developing and Re-engineering Workflows in e-Government Services.” Organized by Datamatrix, February 2009, Dubai, UAE.
- Chen, H-M., Chen, Q., & Kazman R. (2007). The Affective and Cognitive Impacts of Perceived Touch on Online Customers’ Intention to Return in the Web-based eCRM environment. Journal of Electronic Commerce in Organizations, 5(1), 69-93.
- Christensen, C. (1997). The Innovator’s Dilemma: When New Technologies Cause Great Firms to Fail. Boston, MA: Harvard Business School Press.
- He, W., Xu, L., Means, T., & Wang, P. (2009). Integrating Web 2.0 with the case-based reasoning cycle: A systems approach. Systems Research and Behavioral Science, 9.
- Rine, D. (2003). Human exploration and development of space: using XML database Space Wide Web. Information Science: an International Journal, 150, 123-151.
- Wang, P. (2009). Popular Concepts beyond Organizations: Exploring New Dimensions of Information Technology Innovations. Journal of the Association for Information Systems, 10(1).

## Section 1

Semantics and Ontologies

## Chapter 1

## A Semantic Web–Based Approach for Context–Aware User Query Formulation and Information Retrieval

Hanh Huu Hoang
Vienna University of Technology, Austria

Tho Manh Nguyen
Vienna University of Technology, Austria

A. Min Tjoa
Vienna University of Technology, Austria

### ABSTRACT

Formulating unambiguous queries in the Semantic Web applications is a challenging task for users. This article presents a new approach in guiding users to formulate clear requests based on their common nature of querying for information. The approach known as the front-end approach gives users an overview about the system data through a virtual data component which stores the extracted metadata of the data storage sources in the form of an ontology. This approach reduces the ambiguities in users’ requests at a very early stage and allows the query process to effectively perform in fulfilling users’ demands in a context-aware manner. Furthermore, the approach provides a powerful query engine, called context-aware querying, that recommends the appropriate query patterns according to the user’s querying context.

### MOTIVATION

The Semantic Web and ontologies have created a promising background for applying the intelligent techniques in information systems, especially in personal information management

(PIM) systems. In PIM systems, effectively retrieving information from a huge amount data of an individual is a challenging issue. The virtual query system (VQS) (Hoang, Andjomshoaa, & Tjoa, 2006) of the SemanticLIFE framework is an approach of using semantic Web techniques with a user-oriented method in order to tackle this challenge.

The SemanticLIFE project (Ahmed, Hoang, Karim, Khusro, Lanzenberger, Latif et al., 2004) is an effort to realize Vannevar Bush's vision of Memex (Bush, 1945) by providing a general semantic PIM system. The SemanticLIFE system integrates a wide variety of data sources and stores them in an ontological repository. In the VQS-enhanced SemanticLIFE, the user is supported in issuing imprecise queries to retrieve the rich semantic information from the user's historical personal data. However, users themselves often do not actually know or remember the specific qualities of what they are looking for, but have some awareness of other things related to the desired items (Quan, Huynh, & Karger, 2003). The VQS supports users in this nature when querying the information from the huge ontological repository effectively not only in the initial phase with offered “virtual information” but during the query process with the “context-based” querying features.

Furthermore, as mentioned above, the user's nature of asking questions is that the user often does not know what the user is looking for; but the user remembers some concepts about related information the user is looking for. This leads us to a way of querying (browsing/navigating) the system by using redefined query templates (patterns) based on the user's querying context. This would help the user not to be embarrassed in a new phase of query formulation.

The difficulty of query formulation appears not only in the initial phase but it continues in the query process or query refinement. During the query process, the user is asked for new requests using the new knowledge to get the information of interest. In order to ease the user from thinking of new constraints of their queries, we propose a new way based on the users' nature, that is, preferring to customize the query patterns to make new queries. We trace the context of the user's query process and recommend to the user the appropriate query patterns matching up the user's query context.

Our approach originates from the user-side manner in trying to formulate unambiguous requests as early as possible during the querying process. The principle of the approach follows “better known, clearer request” and “customizing than creating.” If users are aware of what information they possess, they could ask precise queries against their stored data. This helps the query refinement process of the system by eliminating ambiguities at a very early stage of the query process. These approaches resulted in our query system. The VQS for the SemanticLIFE framework, with a query language called the virtual query language, and with a new way of query formulation entitled pattern-based and context-aware querying process.

The remainder of this article is organized as follows. The related work to our research is mentioned in Section 2. An overview of the SemanticLIFE project and the VQS is underlined in Section 3. Section 5 describes the details of the “virtual data component.” Section 6 presents the VQS's innovative feature for query formulation and information retrieval. Main points of the VQS implementation are pointed out in Section 8. A summarized example is presented in the Section 9. Finally, the article is concluded with a sketch of the intended future work in Section 10.

### RELATED WORK

Research activities in ontology-based search/ query systems could be classified in to variant categories (Hoang & Tjoa, 2006). In this section we only present two related issues: (a) ontology-enhanced search strategies and (b) query formulation.

### Ontology-Enhanced Search Strategies

With the help of ontology technique, OntoLogger (Stojanovic, Gonzalez, & Stojanovic, 2003) builds a query mechanism by recording the user's behaviors in an ontology and recalling it. OntoLogger, similarly to its general version of the Library Agent (Stojanovic, 2003), is a query system based on usage analysis in the ontology-based information portals. Its query mechanism is based on usage-data in form of an ontology, so-called semantic file log. The structure of the ontology reflects the users' needs. By using this, OntoLogger supports the user in fine-tuning of the user's initial query. Moreover, during the refinement process, the system also uses this log ontology for ranking query results and refinements according to the user's needs.

GeoShare (Hübner, Spittel, Visser, & Vögele, 2004) uses ontologies for describing vocabularies and catalogs as well as search mechanisms for keywords to capture more meaning. During the search process, the user narrows a search space's size by selecting specific domain (thematic, spatial or temporal model). Then the user picks the appropriate concepts from these models and application ontologies, covering all available concepts, to define the concrete query. After that, the user can parameterize the user's query to concretize the retrieval process. In the sequel, the system processes the query and transforms it into the ontology language for the terminological part, where the system looks for equivalent concepts and subconcepts. After processing the query, the system composes a ranked list of relevant information providers based on the weightings of a specific reasoning process.

Semantic Web data consist of ontological and instance data. The actual data the user is interested in are entities belonging to a class, but the domain knowledge and relationships are described primarily as class relationships in the ontology, and this is exemplified in the SHOE search system (Heflin & Hendler, 2000). In SHOE, the user is first provided a visualization of the ontology, and the user can choose the class of instances the user is looking for. The possible relationships or properties associated with the class are then searched, and the user constrains the instances by applying

keyword filters to the various instance properties. A similar approach is also applied in some versions of the SEAL portal (Maedche, Staab, Stojanovic, Studer, & Sure, 2001) and OntologyBroker (Decker, Erdmann, Fensel, & Studer, 1998). However, there are some differences between these systems in their usage ontologies. In SHOE, providers of information can introduce arbitrary extensions to a given ontology. Furthermore, no central provider index is defined. In contrast, OntBroker relies on the notion on an Ontogroup (Decker et al., 1998) and domain specific ontology defining a group of Web users that agree on an ontology for a given subject.

In a further effort of the above approaches, the authors of Haystack (Huynh, Karger, & Quan, 2002) based their user interface paradigm almost completely on browsing from resource to resource (Quan et al., 2003). This is affirmed by scientific results of a search behavior research (Teevan, Alvarado, Ackerman, & Karger, 2004) that actually most human beings seek information via a process they call "orienteering" rather than carefully formulating a query that precisely defines the desired information target. Users often prefer to start from a familiar location, or a vague search, and "home in" on the desired information through a series of associative steps (Karger, Bakshi, Huynh, Quan, & Vineet, 2005).

### Query Formulation

There are two main approaches to reduce the difficulty in formulating queries from user-side. The first trend is going to design a friendly and interactive query interfaces to guide users in generating the queries. The high-rated examples for this trend are geographical RQL (GRQL) (Athanasia, Christophides, & Kotzinos, 2004) and SEWASIE (Catarsi, Di Mascio, Franconi, Santucci, & Tessaris, 2003). GRQL relies on the full power of the RDF/S data model for constructing on the fly queries expressed in RQL (Karvounarakis, Alexaki,
