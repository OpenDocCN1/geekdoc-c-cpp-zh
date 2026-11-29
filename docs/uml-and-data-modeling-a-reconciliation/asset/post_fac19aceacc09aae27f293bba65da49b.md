
objects that share the same attributes, operations, methods, relationships, and behavior.” Note that there are no constraints in either of these definitions as to what kinds of objects or classes are of interest. Anything is an object.

To the extent that the term “object-oriented analysis” continued to be used, it placed much more emphasis on the “object-oriented” than on the “analysis”.

The entity/relationship modeling world uses classes in a similar way to those in UML, but it has a much narrower definition of what constitutes a class. First of all, an “entity” (in the entity/relationship world), unlike an “object” (in the object-oriented world), is not concerned with operations, methods, or behavior. Those belong to the world of “process modeling.” An entity/relationship model is only concerned with the structure of data. Second, an entity class* in an entity/relationship model is not just a class of any “discrete entities with a well-defined boundaries and identities”. It is limited to what Richard Barker calls classes of things or objects “of significance, whether real or imagined, about which information needs to be known or held.”

The entity/relationship orientation being addressed in this book is concerned only with those entities that are of interest to a business, while traditional UML encompasses any objects and classes that one can come up with. Indeed, according to James Martin and James Odell, an “object type” (that is, a “class”) is simply “a concept”.12

10 Ibid., p. 185.

When he first developed the technique of data modeling, Dr. Chen referred to an “entity” as a thing in the world and an “entity type” as the definition of a class of such things. It was an entity type that was represented by a box on the diagram. Over time, however, people became careless and used the word “entity” to refer to the entity type boxes. With the advent of object-orientation, with its clearer distinction between “objects” and “classes”, it became apparent that discipline should be re-introduced to the data modeling world. In the interests of this, and to recognize the common structures of the two worlds, entity types will herein be referred to as entity classes.

11 Richard Barker, 1990, CASE*Method: Entity Relationship Modeling (Wokingham, England: Addison-Wesley).

*Any concept.*

This includes computer elements and artifacts in addition to those of interest to the business.

Does this mean that the UML class diagram *notation* cannot be used to produce conceptual entity/relationship diagrams? Of course it doesn’t. The data model entities to be discussed here are certainly a subset of the objects defined by the three amigos.

The problem for data modelers (whether business modelers or database designers) is that UML is *here*. Whether its flaws, it is widely recognized as a standard. The general public sees no difference between a UML class model and any kind of entity/relationship data model. We can proclaim that UML is fundamentally different from data modeling and has nothing to do with database design—but none of this prevents clients and hiring managers from asking whether you know how to model with UML.

Your author has been one of the most vocal opponents of UML’s approach to class models over the years, primarily on aesthetic grounds, but also because of its design orientation.13 In more recent years, however, he has “gone over to the dark side” and has been working on a project for the Object Management Group (OMG), the creators of UML. That OMG project (**Information Metadata Management** or **IMM**) is initiated to produce a set of metamodels that would describe entity/relationship modeling itself, as well as relational database design, XML Schema design, and others. It was necessary in this project to produce what are essentially “conceptual” entity/relationship models—even for such technologically bound subjects as relational database and XML. Schema design—but since it is the OMG, it was considered politic to use UML Class notation.

Ok, it’s true. It *can* be done. To be sure, the tools for manipulating UML are significantly more complex to use, because UML (even the class models) includes annotations specific to object-oriented design, which are unneeded in an entity/relationship model. With patience, however, an appropriate sub-set of the notation can be lifted and used. It is a matter of learning how to turn off the object-oriented options in the tool.

Numerous software programs are available for drawing UML diagrams. Your author has only used one tool, MagicDraw, offered by NoMagic, Inc. This one he found to be quite adaptable to his requirements. At first it looked as though there were some logical obstacles that prevented conceptual entity/relationship modeling from being done at all.

It turned out, however, that in each case (in MagicDraw, at least), there was always a “secret handshake” that made the required step possible.

It is important to realize the three premises behind the approach described in this book:

- 1) Only entity classes that *pertain to the business at hand* will be treated.
- 2) Only a *subset of the notation used in UML* can be used to represent the semantics of a business or other domain.
- 3) The *meaning* of one symbol is subtly–if fundamentally–different from that used in the object-oriented world. In particular, in UML, “roleName” means something very different from the entity/relationship modeler’s idea of a role name.

With these slightly different meanings, a diagram using these subsets carries exactly the same semantics as a corresponding diagram using the

> ♠ Translation for non-Americans: back in the 19th Century, private clubs would only admit people who revealed their membership by shaking hands in a particular way. To get in, you “just had to know the secret handshake.” Much software is the same way. To get access to a particular feature, “you just have to know ...”

> ♠ “Business at hand” refers to the subject being modeled, which might be a business to be sure, but it might also be a microbiology lab or a space shuttle. The key is that we are interested in describing the “problem space”, not the “solution space.” For convenience in this book the term will be “business”, even though the subject matter could well be other than commercial. In other cases the non-committal “domain” will be used.

Information Engineering, Barker/Ellis, or any other entity/relationship notation.

This book shows you how to do it. It will take familiar concepts and show you how to represent them using the UML class notation. The notation is not (dare we say it?) pretty. But it is viable.

Note, however, that issues with UML modeling notwithstanding, people even within the data modeling community have very different ideas about what constitutes a “good” data model. Be advised, therefore, that this book does reflect the prejudices of your author. He has been doing data modeling for over twenty years, now, and learned from the beginning to address it as a semantic, not a technical, discipline.

This book will reflect that history and those prejudices.

Thus, even as the book will show UML modelers how to expand their horizons to use their notation in a new way, it will also introduce you, as data modelers, to a new notation. Moreover, you should also be able to improve your skills for producing accurate and coherent models of a business or governmental domain—whatever notation you finally adopt.

## Introduction for UML Modelers

> **Premise**: An entity/relationship model is not the same thing as a class model in UML.

Data modelers come in at least two varieties. Some (database modelers) view data modeling as a prelude to database design, and, in fact, include many relational design concepts (such as “foreign keys”) in their data models. Using ERwin as a modeling tool, with its emphasis on database design techniques, is particularly conducive to that way of thinking. The second group (business concept modelers) views data modeling as a way to describe the language of a business without regard for the technology that might one day capture and manage its data. Their assignment is to understand the nature of the organization well enough that system requirements described by business clients can be put in a proper context. This group tends to view the world a bit more abstractly and is concerned with accurately describing the business, without addressing such things as database performance.
