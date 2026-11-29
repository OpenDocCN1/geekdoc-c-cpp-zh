
UML, however, has another way to represent a “list of values”. An enumeration is “a user-definable data type. It has a name and an ordered list of enumeration literal names, each of which is a value in the range of the data type—that is, it is a predefined instance of the data type.” It is represented in this book by a class box with the stereotype <<enumeration>>, as shown in Figure 2-12. Enumerations are described in more detail in Chapter Three.

Note that in Figure 2-12, Internal Organization has an attribute “Internal Org. Type”, which as a data type “internal”. This is linked to the <<enumeration>> Internal Organization Type.

The advantage of this structure is that instead of displaying the assumed attributes of “Name” and “Description”, the diagram shows a list of values. In the example of Figure 2-12, they are “Department”, “Division”, or “Section”.

An association line may be drawn to clarify that the enumeration Internal Organization Type is related to the entity class Internal Organization, but it is not necessary.

![](img/c31c90e53745e5fc12ae82be28946df4_59_0.png)

Figure 2-12. An Enumeration

38 James Rumbaugh, et. al. 1999. Op. cit.

- MagicDraw, the software used to produce all the model drawings in this book, has only one shortcoming that I have discovered: a limit on attribute name length. Hence “Internal Organization Type” had to be abbreviated. The idea should be clear, however.

- In a typical model of any size there can be many ...Type entity classes. Each one has the attributes “Name” and “Description”. Displaying them isn’t very useful. Displaying the list of values in each case is much more useful.

## Namespaces

UML is organized around the object-oriented concept of *namespace*, which refers to a collection of objects to be treated as a named group. The architecture of object-oriented programming is predicated on this concept. The problem with this, however—as described above in the section on relationships—is that it makes it extremely difficult to treat a subject/predicate/object as a logical unit, since the object class cannot be contained in the namespace that is the subject class. A “property” of the subject class is the *rolename* only, without the class that is being named. For example, in Figure 2-11, above, “an example of” can be a property of *Internal Organization*, but “an example of Internal Organization Type” cannot. Moreover, since in the object-oriented world, there can be no duplicate role names, there could not also be “an example of Internal Organization Class”, or some such—even though the total meaning of the predicate is *not* duplicated.

Here is another place where the architectural entity/relationship modeler must part company from the object-oriented designer.

## Object Oriented Design vs. Relational Database Design

Given the conversion described above, it is certainly appropriate for an architectural entity/relationship model to provide a starting point for an object-oriented UML design, just as it can provide a starting point for relational database design. Indeed, the point of architectural modeling is that it is technology independent and can therefore serve as the starting point for any kind of design. The real differences are between the different approaches to design. In one sense, these are not the concern of this book, but it is worth discussing them to provide context.

## Persistent Data

At the technology level, one significant difference in point of view between the object-oriented design and database design camps is the fact that the latter are concerned with *storing* data. This means the structure of data is important, since it determines how to organize data that are relatively permanent. Object-orientation, on the other hand, originated in real-time systems, and it is thus primarily concerned only with the *manipulation* of data. Originally, the data describing the objects manipulated (chiefly fluid flows and the valves that controlled them) were not expected to survive the end of the program’s processing. Object-orientation became a force in commercial data processing in about 1980, with the advent of the personal computer and its graphical user interfaces. As in process control, windows and cursors are transient. By virtue of the applications driven by these interfaces, however, the object-oriented world is now required to deal with **persistent data** – data describing objects that continue to exist after the program is complete. Thus, the issues of connecting to a database, with its different kinds of data structure, take on new importance. What kinds of transformations are required to convert to that structure? Who defines class structure, and how are object-oriented classes mapped to a database? These have become important questions, which, in each case, require a great deal of negotiation to resolve.

## Inheritance

Most significantly, the way data are organized in an object-oriented program is very different from the way they are organized in the industry’s most popular storage medium—the relational database. The structure of object-oriented data makes extensive use of *inheritance* (super-types and sub-types) that cannot be supported directly in relational databases. In addition to being an issue between object-orientation and data management technologies, the problem of this impedance mismatch actually occurs *within* the data world as well. An architectural data model makes extensive use of this same object-oriented concept. Invariably, such models have many super-type/sub-type combinations. From the beginning, it has always been a challenge to translate an entity/relationship model with sub-types into a relational database, with its simple two-dimensional tables and their rows and columns.

Within the data world, however, that’s a translation problem that only occurs when designing a database. Database designers have always recognized two alternatives for dealing with it. Neither is perfect, but each is workable under the right circumstances.

- Make one table for the super-type, subsuming all the sub-types. This has the following effects:
  - Columns specific to one of the sub-types must accept null values for the instances that are of another sub-type.
  - Relationships to one of the sub-types cannot be mandatory.
- Make one table for each sub-type including the super-type columns in each. This has the following effects:
  - The super-type columns are duplicated for each sub-type table.
  - Relationships to the super-type must be duplicated for each sub-type table—constrained by a mechanism insuring that only one of the sub-type tables is referred to at a time by the outside table.
- Make one table for the super-type with its attributes as columns, and one for each sub-type with its attributes as columns. A mandatory, one-to-one foreign key is established from each sub-type to the super-type. A constraint must then be added to ensure that each instance of the super-type is referred to by exactly one instance of a sub-type.

This eliminates the shortcomings of both of the previous approaches, but the constraint mentioned can be very complex to implement.

If the assignment happens once and the issues are resolved for a particular database design, that is a reasonable task.

When an object-oriented designer or programmer has to map an object-oriented data structure to a relational database, the same (imperfect) translation process is required, but it must be navigated frequently, on an ongoing basis. This may require the program to be more complex, but again, once the issues have been resolved, implementing the translation should be straight-forward.

This should not be an issue, although it has generated a disproportionate amount of discussion.

## Security

The object-oriented designer and programmer are accustomed to creating object classes as necessary to solve particular problems. Even if they are presented with a conceptual data model as a starting point, there is nothing in their normal work practices to keep them from at least adding system-oriented classes. Indeed, many of the classes are only defined to last for the life of the program’s execution. Only “moral persuasion” discourages them from changing the architectural model’s class structure.

Once stored, the persistent data are the responsibility of the database administrator, who must implement the mechanisms for enforcing security policies. Above all, the database administrator is responsible for the integrity of the database. This includes both the database structure and its contents. The object-oriented designer and programmer are, in fact, obligated to respond to the security requirements identified by the database administrator. Persistent object classes should not be created without approval from the data base administrator. Programs retrieving data and updating them in a
