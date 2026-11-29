
different from the point of view of the CEO, business owners, architects, designers, programmers, and maintainers.

## Ron Ross (1987)

In 1987, Ron Ross recognized that business rule constraints were mostly outside the realm of data models. Many constraints simply could not be expressed using the data modeling structures. So, in 1994, he published _The Business Rule Book_ [Ross, 1994], which both cataloged business rules and devised a notation to add to the data modeling notation to describe rules.

This was the beginning of an overall movement in the industry to analyze the nature of a company's rules in the context of analyzing other dimensions of its requirements.

## Business Rule Group (1995)

A sub-committee of the IBM user group, GUIDE, was formed in the early 1990s to articulate exactly what constituted business rules, and how to describe them. In 1995, it published the white-paper “Business Rules: What Are They Really?”97 This laid out four categories of rules:

- **Terms** – The words that describe the things that constitute the business. These are usually captured as entity classes and attributes in a data model.
- **Facts** – The linking of terms together to assert something about the business. These are usually captured as relationships in a data model.
- **Definitions** – These are terms that are derived from other terms. Computed attributes can be displayed in a data model, but the definition logic has to be captured as documentation for the model.
- **Action Assertions** – Statements about the business that cannot be described in the data model, although they may well be in terms of entity classes, attributes and relationships shown on the model.

97 The Business Rules Group, 2000, “Defining Business Rules – What Are They Really?” 4th ed., formerly known as the “GUIDE Business Rules Project Report,” (1995). Available at http://www.BusinessRulesGroup.org

## Object Management Group (2008)

A successor organization to the Business Rules Group teamed up with the Object Management Group to create a specification, “Semantics of Business Vocabulary and Business Rules (SBVR),”98 This is a comprehensive guide to semantics, linguistics, and how to use both effectively in describing business rules. It begins with a survey of basic principles of linguistics, including a vocabulary for meaning and representation (of propositions), and a vocabulary for formulating semantics and logic. From this, it provides semantic and logical foundations for business vocabulary and rules. Finally, it describes the structure of a business vocabulary and business rules.

Sections of the specification include:

- What is a Vocabulary?
- Forms of Meaning and Representation
- Logical Formulation of Semantics
- Foundations for Business Vocabulary and Rules
- Business Vocabulary
- Business Rules

## Data Management

The motivation for all the efforts to rationalize data storage, of course, was the requirement to improve the quality of data that are used by the business—both to carry out its operations and to plan for the future. Before companies were so interconnected and so dependent on computer technology, data were as accurate as they had to be to carry out specific tasks. Beginning with the advent of manufacturing planning systems in the early 1970s—that depended on accurate order and inventory data to work—the demand for data quality grew faster than technologies have been able to keep up. If the wrong product is shipped or raw materials are not available for manufacturing, this can be very expensive for the organization.

Achieving data quality has 4 parts:

1. Recognition that data constitute a corporate resource and must be managed accordingly.
2. From this comes organizational sponsorship of comprehensive governance policies and procedures.
3. Well-designed data handling processes
4. A well-designed and understood model of the company's data structure.

Collectively, these come under a relatively new corporate function, **data management**. The existence of this function means that the company cares about the quality of data—not only instances, but the overall architecture. Developing a coherent, well understood model of the data that run the business is important.

## Object-oriented Development

A second major section of information technological history has been the phenomenal growth in the application of object-oriented design and programming. By the mid 1980s, the object-oriented community began to take an interest in modeling data to support design and programming.

## Early Object Modeling

Sally Shlaer and Stephen Mellor wrote their first book on what they called “object” modeling in 1988. In this case, however, instead of modeling entity types, entities, and relationships, they took on a language closer to the world of object-oriented programming: classes, objects, and associations. In the early works, the results were similar to those of the entity modeling authors, but over time, they focused on modeling data as used in object-oriented design, more than on data as used in a business.

## Shlaer & Mellor (1988)

The first book, with the title *Object-Oriented Systems Analysis*, by Sally Shlaer and Stephen J. Mellor, was published in 1988. Its sub-title was *Modeling the World in Data*. This book translated the notions from what they saw as “Information Modeling” into a language more amenable to object-oriented designers. It was based on both Dr. Codd's relational principles and the works on modeling by Dr. Chen (100) and James Martin. (101)

First, a nomenclature issue: They use the term “object” to mean “class”. In their examples, an object might be a kind of tangible object, such as a pipe or a delivery vehicle, a kind of role, such as being a student or an instructor, and so forth. Instances of an object are discussed in the book under the subject of “instance data”. (102)

In Figure B-8, “objects” are represented by boxes connected by associations. Each is labeled with a name.

![](img/c31c90e53745e5fc12ae82be28946df4_166_0.png)

## Figure B-8: Shlaer / Mellor Example

100. P. Chen, 1977, Op. cit.
101. James Martin, 1977, Computer Data-Base Organization (Englewood Cliffs, NJ: Prentice Hall).
102. Sally Shlaer and Stephen J. Mellor, 1988, Op. cit.

Note that in the object-oriented world, a “relationship” is called an “association”.

As with relationships in entity/relationship modeling notations, an association is represented by a line. Unlike other notations, **maximum cardinality** (how many instances of an object are associated with an instance of another object) is shown by single arrowheads (for a single occurrence of the related object), and double arrowheads (for multiple occurrences). **Minimum cardinality** is shown by the letter “C” next to optional related entity classes. For example, “Each **Party** may _sell via_ one or more **Purchase Orders**. Absence of a “C” means the relationship is mandatory.

Table B-7 shows the model elements for all notations, plus the way each of these are addressed in the Shlaer/Mellor notation.

| Model Element | Shlaer/Mellor Approach |
| :--- | :--- |
| Object (Class) | • Square-cornered rectangles.<br>• Called “objects,” not “classes”. |
| Attribute | Displayed inside object boxes. |
| Relationship | • Lines between objects. |
| Relationship Name | • is + preposition. |
| Relationship Cardinality (Minimum and Maximum) | • Maximum: one => single arrowhead; more than one => double arrowhead.<br>• Minimum: “C”, for “conditional”. |
| Identifiers | • Attributes annotated with asterisk (*). |
| Sub-types | • Shown as boxes outside super-type box. |
| Inter-relationship Constraints | • (None). |

## Coad and Yourdon (1990)

By 1990, the world of programming had made serious moves from COBOL and Fortran into the world of Simula-67's successors—first C++ and then Java. This brought to center stage some new concepts in the world:

- Designing programs around the structure of objects, rather than processes.
- Addressing processes as characteristics of those objects.
- Dealing explicitly with “messages” passed between objects.
