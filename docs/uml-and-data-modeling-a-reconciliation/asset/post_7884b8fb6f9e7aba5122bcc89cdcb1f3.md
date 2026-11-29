
is fundamental to the enterprise as a whole. That is, the model captures its essence. Here, an entity is a fundamental "thing of significance to the organization", and an entity class is a collection of such things. A relationship associates a hypothetical instance of an entity class with one or more hypothetical instances of another entity class. This has traditionally been addressed using one of several data modeling approaches and notations.

This model is translatable into English sentences understandable to the business, but it is constrained to language that describes fundamental concepts, not just the more concrete elements that are part of a business's everyday life.

## Designer's View

This architectural model can then be converted to a logical data model that more closely reflects the technology of database management. This is the "Row Four" model, of which there are numerous kinds: This can be relational tables and columns, object-oriented classes, XML Schema tags, or whatever.

Each of the elements shown on the figure has a different view of the world. Not only does the architect see the world differently from the designers, but object-oriented designers see the world quite differently from the relational database designers.

The Unified Modeling Language (UML) was originally designed to support object-oriented design. This is why it was not widely accepted either by architectural modelers or relational database designers.

## Summary

This chapter sets the stage for the rest of the book, acknowledging that there are two very different communities in this industry—the object-oriented and the data-oriented—whose misunderstanding of each other has caused difficulties on several fronts. Actually, there are three communities: the object-oriented developers, the data-oriented analysts, and data-oriented developers. The distinctions are actually three-way:

- Those who support data management and define system requirements on behalf of those who run the business or the government agency.

- Those who design and implement databases either to support operational systems or to support analytical "data warehouses".

- Those who design object-oriented software.

In the context of the Zachman Framework for enterprise architecture, the first group consists of the "architects" who produce models describing the fundamental things of significance to the business and the relationships among them.

The second and third groups consist of designers, each making use of a particular data manipulation and management technology. The second and third group's views are different from each other, and both have different views than the first.

It is the first group that represents the reference point for this book. It is architect's models that we are going to learn how to create here. The notation that the object-oriented group is accustomed to using will be the basis for the modeling approach, but the concerns of the other two groups will very much be reflected in the result.

## Chapter 2: UML and Essential Data Models

The next two chapters cover similar ground. The difference is that Chapter Three offers step by step instructions for creating a conceptual entity/relationship model, while this chapter sets the stage by describing the philosophical differences between the two approaches. Among other things, here we describe the differences between architecture and design, as well as the differences between traditional data models and object models.

## Impedance Mismatch

The Unified Modeling Language was introduced as the unification of multiple languages for describing not only object classes, but also processing, events, use cases, and other artifacts of the system development process. While the various notations are expected to describe the business that is paying the bills for systems projects, it is clear that the objective of the class model was to support object-oriented systems design. This becomes apparent as we try to use the notation to describe business concepts without regard for technology.

Even so, the class diagram is closely enough related to the more business-oriented entity/relationship model, that the approach described in this book is possible. The design perspective, however, is sufficiently different from the architectural perspective that the differences must be made explicit to proceed.

First, it must be recognized that the underlying structure of a relational database is vastly different from the underlying structure of object-oriented code, and the problems associated with translating one to the other have led to the adoption of the term, *impedance mismatch* to describe those problems.

The term "impedance mismatch" is borrowed from electrical engineering. In electrical engineering, the term "impedance matching" refers to the use of a transformer to make the load (impedance) required on a target device (such as a loudspeaker) match the load produced on a source device (such as an amplifier).16 In the information technology industry, the expression was originally coined to describe the problems associated with converting between object-oriented classes, with their hierarchical structures, and relational structures that are limited to simple two-dimensional tables.17

That a conversion is required to go from one mode of to the advent of the personal computer's graphic user interfaces, the object-oriented languages of SmallTalk and C++ took on more significance. All of these languages were particularly well suited for manipulating the "real time" interactive objects that appear on a modern computer screen. Java came along in 1995, and was particularly suitable for animating web pages on the newly emerging World Wide Web. From all of this grew object-oriented design and object modeling, ultimately resulting in UML.

- **Data Architecture (1970 – Present)** – During the 1960s, people began to try to assemble data into databases. It was Dr. Codd's introduction of relational theory in 1970 that changed all that. Over the next 20 years, the industry moved to accepting relational databases as the standard. In parallel with that were more sophisticated techniques for defining system requirements: data modeling and structured systems analysis, along with other modeling tools and techniques. During this period, companies came to understand that data and information are corporate assets to be managed—even more than the hardware and software that produces them. Data management became an important profession.

The stream that is "Object-oriented Development" is noteworthy for being dominated by the technology of computer programming. Both the languages themselves and the way people organized programs were the domain of people whose lives were dominated by the task of producing working, effective, and powerful program code. Data are seen by these people as elements to be manipulated by programs. Even the insight of object-orientation—organize the programs around data, rather than processes—did not change the fundamental fact that programs are "processes".

The stream that is here labeled "Data Architecture" is noteworthy for not being dominated by technology at all. While database technologies have formed a large part of the history of this field, the focus of this stream is less on the technology than on how the data are gathered, processed, and—most significantly—*used* in the business. Data are treated as resources to be managed, manipulated, and controlled. Technology's role is to make that possible. Who produces data? What transportation and translation occurs before they get to their ultimate consumers? Who has the right to modify data structures? Who has the right to have access to the data? These are among the questions addressed by data management. Programs are written to support the actors that manipulate data themselves, but it is the retention and security of those data that are most important.
