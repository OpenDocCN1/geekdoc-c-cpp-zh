This same example will be used to demonstrate all the techniques that follow. The model shows entity types, attributes, and relationships. It also has examples of both a super-type/sub-type combination and a constraint between relationships.

In the diagram, each PURCHASE ORDER is related to a single PARTY and to one or more examples of either one PRODUCT or one SERVICE.

The diagram also includes two entity types (EVENT and EVENT CATEGORY) in an unusual relationship. In most “one-to-many” relationships, the “one” side is mandatory (“... must be exactly one”), while the “many” side is optional (“... may be one or more”). In this example, the reverse is true: Each EVENT may be in one and only one EVENT CATEGORY (zero or one), and each EVENT CATEGORY must be a classification for one or more EVENTS (one or more). That is, an EVENT may exist without being classified, or it may be in one and only one EVENT CATEGORY. An EVENT CATEGORY can come into existence, however, only if there is at least one event to put into it.

Table B-1 shows the standard elements that go into any data model, and the particular way each is addressed in Dr. Chen’s notation.