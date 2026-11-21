long as they publish the same interface(s). As my friend Mike Nash says, modularity "enables us to change our minds faster."

+   - Comprehensibility: Cohesive modules with well-defined boundaries are much easier to study and understand individually, and ultimately this leads to a greater understanding of the whole application.

+   - Parallel development: Modules can be developed virtually independently of each other, making it possible for development teams to split up tasks along module boundaries.

+   - Improved testability: Although both unit testing and integration testing are good practices, another level of testing can be achieved by testing each module as a cohesive unit.

+   - Reuse and flexibility: Depending on the scope of a module and how well its functionality is abstracted, it's very possible to take a module designed for one application and reuse it in a completely different application. On a larger scale, it's even conceivable that a selection of modules used in one application could be reassembled in another context to produce a different application.

It probably won't come as much of a surprise that modularity is not a new idea. It's a common tactic in the manufacture of all kinds of systems, software or otherwise. In fact, in their 1970 book (see Designing Systems Programs [GP70]), Richard Gauthier and Steve Ponto summarize the benefits of modularity:

A well-defined segmentation of the project effort ensures system modularity. Each task forms a separate, distinct program module. At implementation time each module and its inputs and outputs are well-defined; there is no confusion in the intended interface with other system modules. At checkout time the integrity of the module is tested independently; there are few scheduling problems in synchronizing the completion of several tasks before checkout can begin. Finally, the system is maintained in modular fashion; system errors and deficiencies can be traced to specific system modules, thus limiting the scope of detailed error searching.

Most programming languages offer some degree of support for modularity. There are even some legacy programming languages such as Modula-2 and MIL that were created with modularity as a core concern.