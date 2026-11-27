
create a PIM from the restructured PSM. The approach presents two limitations. First, the abstraction rules have to be defined manually. Second, the extracted PIM cannot be reused since the names of its model elements are not meaningful as the source of extraction is an assembler source code.

## 5 Conclusion

In this paper, we proposed a new approach to enable the modernization of legacy object-oriented systems through a model-driven migration. We presented the key elements of the approach. We described an automatic process for discovering the PIM of the legacy system. This PIM is expressed in a UML class diagram. We finally presented the results of our validation process.

The main contribution of our approach lie in the automation brought upon by the deployed algorithm in the discovery process of the necessary model from the source code of a legacy object-oriented system. This discovered model will achieve better the migration of this legacy system to a model-driven environment.

## 6 References

- [1] R. C. Seacord, D. Plakosh, and G. A. Lewis, Modernizing Legacy Systems: Software Technologies, Engineering Processes, and Business Practices: Addison Wesley Professional, 2003.
- [2] OMG, "Architecture-Driven Modernization Task Force. Architecture-Driven Modernization scenarios," 2006.
- [3] J. Miller and J. Mukerji, "MDA Guide Version 1.0.1," Object Management Group omg/2003-06-01, 2003.
- [4] OMG, "MOF QVT Final Adopted Specification," 2005.
- [5] G. Chénard, I. Khriss, and A. Salah, "Towards the Discovery of Implementation Platform Description Models of Legacy Object-Oriented Systems," presented at the Workshop on Processes for Software Evolution and Maintenance (WoPSEM 2010) Massachusetts, United States, 2010.
- [6] G. Chénard, I. Khriss, and A. Salah, "Towards the Automatic Discovery of Platform Transformation Templates of Legacy Object-Oriented" presented at the Models and Evolution (ME) 2012 workshop a satellite event at MoDELS 2012, Innsbruck, Autriche, 2012.
- [7] G. Reece, Database Programming with JDBC and Java, Second Edition: O'Reilly & Associates, Inc., 2000.
- [8] I. Philippow, D. Streitferdt, M. Riebisch, and S. Naumann, "An approach for reverse engineering of design patterns," Software and Systems Modeling, vol. 4, pp. 55-70, 2005.
- [9] I. Khriss and G. Chénard, "A new approach for model-driven modernization of legacy object oriented systems," Université du Québec à Rimouski, 2016.
- [10] H. Brunelière, J. Cabot, J. Frédéric, and M. Frédéric, "MoDisco: a generic and extensible framework for model driven reverse engineering," presented at the Proceedings of the IEEE/ACM international conference on Automated software engineering, Antwerp, Belgium, 2010.
- [11] P. Clau, M. Liliana, and F. Liliana, "Recovering Use Case Diagrams from Object Oriented Code: An MDA-based Approach," in Information Technology: New Generations (ITNG), 2011 Eighth International Conference on, 2011, pp. 737-742.
- [12] L. Martínez, C. Pereira, and L. Favre, "Recovering sequence diagrams from object-oriented code: An ADM approach," in International Conference on Evaluation of Novel Approaches to Software Engineering (ENASE), 2014, pp. 1-8.
- [13] Q. Li, S. Hu, P. Chen, L. Wu, and W. Chen, "Discovering and Mining Use Case Model in Reverse Engineering," in Fuzzy Systems and Knowledge Discovery, 2007. FSKD 2007. Fourth International Conference on, 2007, pp. 431-436.
- [14] R. Pérez-Castillo, I. García-Rodríguez de Guzmán, M. Piattini, and A. S. Places, "A case study of business process recovery using an e-government system," Software: Practice and Experience, vol. 42, pp. 159-189, 2012.
- [15] A. Sadykovkh, L. Vigier, A. Hoffmann, J. Grossmann, T. Ritter, E. Gomez, et al., "Architecture Driven Modernization in Practice - Study Results," presented at the Proceedings of the IEEE International Conference on Engineering of Complex Computer Systems, Potsdam, Germany, 2009.
- [16] S. Fleurey, E. Breton, B. Baudry, A. Nicolas, and J.-M. Jézéquel, "Model-Driven Engineering for Software Migration in a Large Industrial Context," presented at the Proceedings of the international conference on Model Driven Engineering Languages and Systems, Nashville, United States, 2007.
- [17] F. Chen, H. Yang, B. Qiao, and W. C.-C. Chu, "A Formal Model Driven Approach to Dependable Software Evolution," presented at the Proceedings of the International Computer Software and Applications Conference, Chicago, United States, 2006.

## Domain Modelling and Language Issues for Family History and Near-Tree Graph Data Applications

C.A. Maddra and K.A. Hawick
Computer Science, University of Hull, Cottingham Road, Hull HU6 7RX, UK.
Email: {c.maddra, k.a.hawick}@hull.ac.uk
Tel: +44 01482 465181 Fax: +44 01482 466666

April 2016

### ABSTRACT

Domain-Specific Modelling is a powerful software engineering approach to building complex software systems. Domain-Specific Languages provide a powerful way of capturing and encapsulating the applications vocabulary and central ideas for whole families of software applications. We describe some domain-specific modelling approaches and techniques based around the application domain of family history or genealogy systems where the central data model is a near tree-like structure. We discuss how: querying; modification; and aggregation patterns of operation can be implemented in a number of ways for this domain application. We explore the scalability of the DSL approach and discuss wider issues in model and language development.

### KEY WORDS

software design; tree data; genealogy applications; domain-specific languages.

## 1 Introduction

Domain specific modelling [23, 39] provides an important software engineering approach to formulating software designs based upon important features such as data models and key data structures for specific application areas. In this article we focus on the application area of family tree storage and analysis software.

Domain-Specific Languages (DSLs) [13, 34] are little programming languages, that are often customizable [4] and are typically designed for use around exclusively around a chosen domain. Current popular general purpose languages such as C, C# and Java all focus on the implementation level [6, 18] of software at machine or virtual machine level. DSLs aim to provide what can be seen as a suitable compromise between hard to express to execute vague human conversation at the solution level. The holy grail of a DSL project is to capture the essence of a family of applications within a DSL to allow separation of concerns from the implementation boilerplate and the solution creativity. This then allows multiple applications to be created without having to waste intellectual capital on the code intelligently automated by the DSLs back end. The separation can also allow for portability across different architectures through using different back ends. Popular examples of DSLs include CSS, Regex, Flex/Bison, Blitz++, Make and JMock exceptions. DSLs are not a mere set of libraries allowing you to plug other people algorithms into your solution at implementation level but a language which allows writing new algorithms and reusing others in the domains level of abstraction. This is code automation rather than just manual reuse. DSLs allow the user to work at the correct level of abstraction for writability, readability and maintainability. Writing at this level of abstraction captures the intention of the programmer rather than the byproduct of their intention in the form of an implementation [30].

The DSL approach has found uses in applications areas including: automatic structural optimisation for agent-based models [19]; operating systems development [7]; tile assembly in biological applications [8]; image processing [14]; wireless sensor nets [29]; and network systems configuration [36]. DSLs also find use more directly in development of software tools and software itself such as software version conversions [12]; code generation [24]; and program generation [27].

Generally DSLs are implemented as a user interface over a semantic model to maintain separation of the user interface and back end logic. A semantic model is an executable implementation of a domain generally in the form of one or more libraries implemented in a high level programming language. The DSL acts as the user interface to this semantic model, shielding the user from the technical implementation and allowing them to focus on the solution space. There may be many DSLs over a single semantic model allowing programmers to only concern themselves with the sub-domains they want to while retaining all code in a single base. Although there is no explicit extra functionality, a convenient way of populating the semantic model allows for more complicated systems to be created without concern of the underlying implementation. In other words, a DSL can allow the programmer to spend their intellectual capital on the problem domain rather than the solution space. The enhanced leverage on the underlying semantic model allows greater efficiency of thought and thus more functionality for the same work. This can be likened to the increase in productivity the manufacturing industry has seen from their progressive increase in automation and componentisation.
