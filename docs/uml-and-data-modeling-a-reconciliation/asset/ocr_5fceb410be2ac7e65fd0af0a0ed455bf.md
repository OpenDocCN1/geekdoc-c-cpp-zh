While the semantic web is very closely related to the conceptual entity/relationship diagram, there are two very significant differences (ok, “impedance mismatches”, if you will) between the outlooks represented by the conceptual data modeling approach to describing the world and the semantic web approach:

First of all, data modeling (and its cousin, database design) operates under what is called the closed world assumption. Given that practitioners are concerned with the quality of the data managed, it is assumed that if incoming data do not conform to what is known to be true, they must be false.

The Semantic Web, on the other hand, is based on the open world assumption. This is valuable when analyzing a large body of previously unstructured (and relatively undocumented) data. Here it is assumed that if we have not explicitly said that something is false, it could be true.

For example:

Assume that a database is created according to the model assertion: “Each City must be located in one and only one State”.

Now imagine that a record arrives that has a City (say “Portland”) with no State specified.

The database would reject it because it violates the requirement that a state must be specified.

The Semantic Web, on the other hand, would accept it as something we know. Something that calls itself a City with the name “Portland” exists. That there is information that is missing is of no consequence in this world view.

Now imagine that a record arrives that specifies a City of “Portland” and a State of “Maine”.

In both views of the world, this is fine. It follows the rules.

But now imagine that a second record arrives that specifies a City of “Portland” and a State of “Oregon”.

Oops! This violates our rule that says a City can be in one and only one State. The problem is, both of these