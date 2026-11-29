database must be subject to security restrictions. These constraints put an added burden on the object-oriented designer and programmer. This cannot be helped.³⁹

# Summary

This chapter laid out the essential distinctions between data modeling and object-oriented modeling.

The issues are actually more subtle than first appears, however, since the data modeling world itself is divided between the database design and the architectural modeling perspectives. So, in this chapter, we distinguished first between architectural entity relationship modeling and object-oriented design (as represented by UML). After that, we distinguished between relational database design and UML's object-oriented design.

In the first category, there are five issues between architectural models and object-oriented design models. Specifically, creating an architectural model using the UML notation will require:

+   - Limiting the classes addressed to the things of significance to the domain.
+   - Addressing behavior with models other than the class model.
+   - Instituting a discipline in the naming of relationship/association “roles”, and modifying the assumptions of UML to allow this approach to be captured as “role names”.
+   - Making use of data types and enumerations to address the entity/relationship concept of “domain”.
+   - Understanding the constraints imposed by “namespaces”.

In the second category, there are three differences between the two design approaches that have generated friction between these two groups for many years:

+   - Objects created in an object-oriented program do not “persevere” unless provision is made to store it. Storing it in a relational database is not straightforward.