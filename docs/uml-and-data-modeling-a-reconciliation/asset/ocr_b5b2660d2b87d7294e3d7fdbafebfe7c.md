statements are true statements. The database will bounce the second record, causing considerable problems further down the road.

The Semantic Web simply comes back and asks:

Does the name “Maine” refer to the same State as the name “Oregon”, or

Is the City named “Portland” that is in “Maine” a different City than the City named “Portland” that is in “Oregon”?

Note that the Semantic Web is semantically much richer than any of the data modeling approaches described thus far in this book.

A second difference between an entity relationship diagram and a semantic web ontology is the relationship between entity classes and relationships. In the former case, entity classes are defined first and then relationships and attributes are defined as properties of them. This has the effect that, for example, if each city must be *located in* one state, and each state must be *located in* one country, there are here two relationships that happen to have the same name (“located in”), each of which is a property of its respective entity class.

In the case of a semantic web ontology, properties (both attributes and relationships) are defined first and only then are the classes defined that have those properties. In the example, that means that there is only one relationship called “located in” which happens to be applied between city and state, and again between state and country.

If you assume the rule that all relationships must be named uniquely, you can name the relationships “located in state” and “located in country”, but that isn’t elegant. It does mean that they can be described in a straightforward way, however. If, on the other hand, you want to permit duplicate relationship names, you have to say something like:

Both City and State are members of the class of things that happen to be “located in” something. In the first case, all values of the State a City may be *located in* are from the class **State**. In the second case, all values of the