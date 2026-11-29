in that language had its precursors in the Object Modeling Technique (OMT) described in this book.

Figure B-10 shows an example of an “object model” in the Object Modeling Technique. The boxes represent classes—sets of similarly defined objects. In this case, each class box is in three sections:

+   - The name of the class.
+   - A list of attributes.
+   - A list of behaviors.

Encapsulating the behavior of the class is the major difference between the approach taken by object modelers and that taken by data (entity) modelers. It is the premise behind object-orientation that the structure of objects and their behavior are addressed at the same time. An entity/relationship data model, on the other hand, is only concerned with structure.

This notation has the disadvantage that cardinality and optionality notations are not orthogonal. In the main example, the most common configuration is a solid circle to mean “zero, one, or more,” paired with a simple line meaning “exactly one”. As shown in the Event/Event Category example, however, “at least one or more” is represented by “1+” and “zero or one” is represented by an open circle.

The Object Modeling Technique defines a policy for naming roles that is carried forward into UML. First, relationships themselves each have a single name (a verb phrase). The modeler, however, is constrained to naming the relationship in one direction only. There are no rules for clarifying which direction to read, so your author has taken the liberty of positioning those shown in Figure B-10 to be read clockwise.

Mr. Rumbaugh and his colleagues view a binary association role as a traversal from one object to a set of associated objects. This is different from a data modeler’s view of an association as being a predicate structure relating two classes. “Each role on a binary association identifies an object or set of objects associated with an object at the other end. From the point of view of the object, traversing the association is an operation that yields related objects. The role name is a derived attribute whose value is a set of related objects.” (emphasis added) [Rumbaugh, 1991, p. 34].

This means that role names here are nouns. Thus, Figure B-10 asserts that Order plays the role of being a “whole” and Line Item plays the role of being a “part”. More significantly, in many cases a class plays no role