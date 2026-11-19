There is an important difference between the two applications. In Example 4.2, the call to the project-specific function, addMp3File(), occurs inside the definition of the function, resumeAddDir(), that manages the iteration, severely limiting the reusability of that function. In Example 4.3, QDirIterator manages the iteration. The call to addMp3File() occurs in the client code for QDirIterator (main()) and, thus, can have no effect on the reusability of that class. Using the iterator pattern in appropriate places can make your code much simpler and easier to reuse.

# 4.3 Relationships

When there is a one-to-one or a one-to-many correspondence between objects of certain types, we use a variety of connecting lines to describe a relationship between them in a UML class diagram.

In Figure 4.1, the line connecting the classes expresses a particular relationship between them.

![](bbox=[0.34, 0.46, 0.66, 0.6])

FIGURE 4.1 One-to-Many Relationship

In the context described by this diagram, there can be many Person instances working for exactly one Employer. This can be denoted by the multiplicity specifier at each end of the relationship: 1 at the Employer end, and * at the Person end. The * takes on its regular expression definition, of “0 or more” (Section 14.3).

Revisiting Figure 2.6, another set of relationships is revealed when you look at the company from the Employer’s viewpoint. Figure 4.2 shows three kinds of relationships.