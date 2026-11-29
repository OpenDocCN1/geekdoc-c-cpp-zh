
## Three Schema Architecture (1972)

In 1972, the American National Standards Institute's Standards Planning and Requirements Committee (SPARC) established a Study Group on Database Architectures. In February of 1975, they published an interim report which explained in detail the gross architecture they had developed for information systems.

At the heart of the report was the “three-schema approach” to database management. The three were:

- **Conceptual Schema** – This “embodies the ‘real world’ view of the enterprise being modeled in the data base. It represents the current ‘best model’ or ‘way of doing business’ for the enterprise.”
- **External Schema** – “The various users of the database management system operate on sub-sets of the total enterprise model which are relevant to their particular needs.” These subsets are represented as “external schemas.”
- **Internal Schema** – “The ‘machine view’ of the data is described by the internal schema. This schema describes the stored representation of the enterprise’s information.”

The ANSI committee viewed the problem from the point of view of a database management system. Over time, however, it became clear that the three schemas could be viewed from the point of view of data management itself.

For example, while the ANSI committee saw the *external schema* as the domain of application programs, it is true that they also represent the different views of various *people* in the organization, with various ways of looking at the same body of data. Among other things, the *semantics* used to describe each person’s world may be different.

Moreover, the description of the *internal schema* sort of passed over lightly that there were actually two things going on: First is the organizational approach used by any particular data management technology (e.g. relational, hierarchy, network, flat files, etc.). This is called by some the “logical hierarchy”, or logical model. In addition, the internal schema contains the description of “how” the data are stored, i.e., record implementation techniques, field implementation techniques, syntax of data values, etc. This may be called the “physical schema”, or the physical model.

It is the conceptual schema that brings all of these views together in a single representation that embodies the concepts of the company as a whole. Each of the concepts of an external schema must be represented in some way in a conceptual model, but in a way that does not conflict with other views of the same data. That is, both the elements of the external schema and the logical schema should be sub-types of elements in the conceptual schema.

Figure B-2 shows the schemas laid out in a bit more modern form.⁶⁹

![](img/c31c90e53745e5fc12ae82be28946df4_145_0.png)

Figure B-2: The Three (Well Four, actually) Schema Architecture

⁶⁹ David C. Hay, 2003, Requirements Analysis: From Business Views to Architecture (Englewood Cliffs, NJ: Prentice Hall PTR).

Note that these different views are intended to be relatively independent of each other. New database technologies can be introduced without affecting the conceptual model. The conceptual model can be changed without affecting the external views of the world.

## Dr. Peter Chen (1976)

Peter Chen invented entity/relationship modeling in the mid-1970s [Chen, 1977], and his approach remains widely used today. It is unique in its representation of relationships and attributes. Relationships are shown with a separate diamond-shaped symbol on the relationship line, and attributes are shown in separate circles, instead of as annotations on each entity type. A sample model is shown in Figure B-3.

![](img/c31c90e53745e5fc12ae82be28946df4_146_0.png)

Figure B-3: A Chen Model

This same example will be used to demonstrate all the techniques that follow. The model shows entity types, attributes, and relationships. It also has examples of both a super-type/sub-type combination and a constraint between relationships.

In the diagram, each PURCHASE ORDER is related to a single PARTY and to one or more examples of either one PRODUCT or one SERVICE.

The diagram also includes two entity types (EVENT and EVENT CATEGORY) in an unusual relationship. In most “one-to-many” relationships, the “one” side is mandatory (“... must be exactly one”), while the “many” side is optional (“... may be one or more”). In this example, the reverse is true: Each EVENT may be in one and only one EVENT CATEGORY (zero or one), and each EVENT CATEGORY must be a classification for one or more EVENTS (one or more). That is, an EVENT may exist without being classified, or it may be in one and only one EVENT CATEGORY. An EVENT CATEGORY can come into existence, however, only if there is at least one event to put into it.

Table B-1 shows the standard elements that go into any data model, and the particular way each is addressed in Dr. Chen’s notation.

### Table B-1: Chen Model Elements

| Model Element | Chen Approach |
| :--- | :--- |
| Entity Type | • Represented by square-cornered boxes. |
| Attribute | • Shown separately from the entity type boxes, each in a circle labeled with the attribute's name.<br>• There are no diacritical marks to show optionality. |
| Relationship | • A two-dimensional symbol—a rhombus—on the line between two or more entity types.<br>• Relationships do not have to be binary.<br>• A "many-to-many" relationship does not require converting it into an associative or intersect entity type.<br>• May have attributes.<br>• (Note how "quantity", "actual price", and "line number" are attributes of the relationship Order-Line in Figure B-3.) |
| Relationship Name | • A single noun.<br>• The ends of relationship lines are not labeled. |
| Relationship Cardinality (Minimum and Maximum) | • Second number is maximum (1 => "no more than one"; n => "one or more").<br>• In later versions, first number is minimum (0 => "may be"; 1 => "must be"). |
| Identifiers | • While Mr. Chen recognizes the importance of attributes as entity-type unique identifiers, his notation makes no provision for showing this.<br>• If the unique identifier includes a relationship to a second entity type, the relationship is named "E", the line into the dependent entity type becomes an arrow, and a second box is drawn around this dependent entity type.<br>• (Figure B-4 shows a relationship part of the unique identifier of PURCHASE ORDER.)<br>• No attributes that are part of the identifier are marked. |
| Sub-types | • Though not in Mr. Chen's original work, the technique was extended to include this by Mat Flavin and Robert Brown.<br>• Represented by separate boxes, collectively connected to the super-type by a small rhombus, and each relationship to a sub-type has a bar drawn across it. In Figure B-1, for example, PARTY is a super-type, with PERSON and ORGANIZATION as its sub-types. Similarly, a CATALOGUE ITEM must be either a PRODUCT or a SERVICE. |
| Inter-relationship Constraints | (Not done) |

![](img/c31c90e53745e5fc12ae82be28946df4_149_0.png)

Figure B-4: Existence-Dependent Relationship.

## Business Analysis

## Structured Analysis

If Dr. Dijkstra's structured programming described the best practices for arranging program code, and Messrs. Yourdon's and Constantine's structured design described the best practices for organizing program modules, then it was structured analysis developed by Tom DeMarco, as well as Chris Gane and Trish Sarson, that addressed the question of what programs should be written in the first place. In two different books, they reveal data flow diagrams—graphic representations of the way a business processes data. The two books used different symbols, but presented fundamentally the same concepts. The diagrams were in terms of:

- Processes, where a process is the fact that one or more input kinds of data are transformed into one or more output kinds of data,
- External entities, which are the organizational units that are the ultimate sources and destinations of all data,
- Data stores, which are the fact that data are stored between processes, as in “pending purchase orders”, for example, and
- Data flows, the links between all of these elements.

All data originate from one or more external entities, and then pass, via data flows, to processes, and from there either to other processes, data stores, or external entities.

73 Tom DeMarco, 1978, Structured Analysis and System Specification (Englewood Cliffs, NJ: Prentice-Hall).
74 Chris Gane and Trish Sarson, 1979, Structured Systems Analysis: Tools and Techniques (Englewood Cliffs, NJ: Prentice Hall).
