You add new entities (basically classes of objects) to the left list in the editor window by clicking the Add Entity button near the bottom left. Add attributes (essentially instance variables for entities) by clicking the Add Attribute button at the bottom right. Double-click any individual entity or attribute name to change it; use the Type pop-up to set an attribute’s type.

Use the center portion of the editor to customize your attributes and relationships. Relationships are the optional ways entities relate to each other in the database. An inspector to the right provides context-specific settings. In Figure 12-1, it’s showing details for the Person entity’s emailAddress attribute.

The Entity editor provides two layout styles. Toggle between the table view and an object graph by tapping the Editor Style buttons at the bottom right of the editor pane.

The detail table style shown in Figure 12-1 provides a list of each entity, attribute, and relationship defined in the model. The object graph offers a grid-based visual presentation of the entities you have defined, allowing you to visualize and edit entity relationships—the way entities relate to each other. For example, a parent can have several children and one spouse. A department may include members, and a manager may serve on several committees.

# Attributes and Relationships

Each entity may include attributes, which store information such as a name, a birth date, a designation, and so forth. The Objective-C object that corresponds to an entity expresses properties defined by these attributes.

Each entity may also define relationships, which are links between one object and another. These relationships can be single, using a one-to-one relationship (spouse, employer), or they can be multiple (children, credit card accounts), using a one-to-many relationship. In addition, relationships should be reciprocal, providing an inverse relationship (my child, his parent).

Select an entity to start adding attributes. With the entity selected, tap the Add Attribute button at the bottom right of the editor pane. (Or tap and hold this button to choose either Add Attribute, Add Relationship, or Add Fetched Property.) Each attribute has a name and a data type, just as you would define an instance variable.

Relationships provide pointers to other objects. When working with the Graph editor, you can Control-drag to create them. Arrows represent the relationships between the various kinds of entities in a project.

At the simplest level, you can work with just one entity and without relationships, even though Core Data offers a fully powered relational database. Most iOS applications do not require a high level of sophistication. A flat database with section attributes is all you need to power table views and collection views.

To build the model in Figure 12-1, create a Person entity and add these seven attributes: emailAddress, gender, givenname, middleinitial, occupation, surname, and section. Set each type to String.