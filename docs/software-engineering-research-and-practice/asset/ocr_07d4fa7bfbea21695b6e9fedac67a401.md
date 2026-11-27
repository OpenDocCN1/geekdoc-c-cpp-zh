# Domain Modelling and Language Issues for Family History and Near-Tree Graph Data Applications

C.A. Maddra and K.A. Hawick
Computer Science, University of Hull, Cottingham Road, Hull HU6 7RX, UK.
Email: {c.maddra, k.a.hawick}@hull.ac.uk
Tel: +44 01482 465181 Fax: +44 01482 466666

April 2016

# ABSTRACT

Domain-Specific Modelling is a powerful software engineering approach to building complex software systems. Domain-Specific Languages provide a powerful way of capturing and encapsulating the applications vocabulary and central ideas for whole families of software applications. We describe some domain-specific modelling approaches and techniques based around the application domain of family history or genealogy systems where the central data model is a near tree-like structure. We discuss how: querying; modification; and aggregation patterns of operation can be implemented in a number of ways for this domain application. We explore the scalability of the DSL approach and discuss wider issues in model and language development.

# KEY WORDS

software design; tree data; genealogy applications; domain-specific languages.

# 1 Introduction

Domain specific modelling [23, 39] provides an important software engineering approach to formulating software designs based upon important features such as data models and key data structures for specific application areas. In this article we focus on the application area of family tree storage and analysis software.

Domain Specic Languages (DSLs) [13, 34] are little programming languages, that are often customizable [4] and are typically designed for use around exclusively around a chosen domain. Current popular general purpose languages such as C, C# and Java all focus on the implementation level [6, 18] of software at machine or virtual machine level. DSLs aim to provide what can be seen as a suitable compromise between hard to express to execute vague human conversation at the solution level. The holy grail of a DSL project is to capture the essence of a family of applications within a DSL to allow separation of concerns from the implementation boilerplate and the solution creativity. This then allows multiple applications to be created without having to waste intellectual capital on the code intelligently automated by

the DSLs back end. The separation can also allow for portability across different architectures through using different back ends. Popular examples of DSLs include CSS, Regex, Flex/Bison, Blitz++, Make and JMock exceptions. DSLs are not a mere set of libraries allowing you to plug other people algorithms into your solution at implementation level but a language which allows writing new algorithms and reusing others in the domains level of abstraction. This is code automation rather than just manual reuse. DSLs allow the user to work at the correct level of abstraction for writability, readability and maintainability. Writing at this level of abstraction captures the intention of the programmer rather than the byproduct of their intention in the form of an implementation [30].

The DSL approach has found uses in applications areas including: automatic structural optimisation for agent-based models [19]; operating systems development [7]; tile assembly in biological applications [8]; image processing [14]; wireless sensor nets [29]; and network systems configuration [36]. DSLs also find use more directly in development of software tools and software itself such as software version conversions [12]; code generation [24]; and program generation [27].

Generally DSLs are implemented as a user interface over a semantic model to maintain separation of the user interface and back end logic. A semantic model is an executable implementation of a domain generally in the form of one or more libraries implemented in a high level programming language. The DSL acts as the user interface to this semantic model, shielding the user from the technical implementation and allowing them to focus on the solution space. There may be many DSLs over a single semantic model allowing programmers to only concern themselves with the sub-domains they want to while retaining all code in a single base. Although there is no explicit extra functionality, a convenient way of populating the semantic model allows for more complicated systems to be created without concern of the underlying implementation. In other words, a DSL can allow the programmer to spend their intellectual capital on the problem domain rather than the solution space. The enhanced leverage on the underlying semantic model allows greater efficiency of thought and thus more functionality for the same work. This can be likened to the increase in productivity the manufacturing industry has seen from their progressive increase in automation and componetisation.