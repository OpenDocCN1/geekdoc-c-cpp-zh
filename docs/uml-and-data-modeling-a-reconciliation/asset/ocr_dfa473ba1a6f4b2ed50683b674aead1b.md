class. For example, the entities just described might be instances of Person, Geographic Location, Purchase Order, and Project Role Assignment, respectively.

This is a subset of the UML concept of class. The UML symbol for class can be used if it is understood to mean only entity/relationship model classes—that is, things of significance to the enterprise—and only if the conventions described here for naming are followed. Thus, as stated, the only classes we are interested in are entity classes.

This is an example of the need to identify the model, as a whole, as an architectural model, not a design model. Other examples follow. What is significant is that architectural model notation and constraints apply throughout.

By convention, the name of an entity class is in the singular, and refers to an instance of that class. Hence, as shown in Figure 3-1, Order and Line Item are acceptable. The name “Project History” is not. An entity class called Project, on the other hand, could contain instances over time, so it may, in effect, be a project “history.” “Project History” as a name, however, is not acceptable. Database table names are not allowed, nor are abbreviations or acronyms.* Classes that are computer artifacts (“window”, “cursor”, and the like) are not allowed.

![](bbox=[0.242, 0.534, 0.792, 0.672])

+   * Also by convention in this book, UML entity classes are shown in lower case, with an initial upper case character. Where models are shown using the Barker-Ellis notation, entity class names are shown entirely in upper case. (This is a restriction of the modeling tool used for those.)

+   * If the acronym is widely accepted in the organization, and if everyone agrees on what it means, and if to spell it out would be too long and clumsy, then it may be permissible to use it in an entity class name. Maybe.