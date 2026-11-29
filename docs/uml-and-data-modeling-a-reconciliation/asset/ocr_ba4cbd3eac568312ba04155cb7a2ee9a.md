# Attribute

The UML definition of *attribute* is effectively the same as that for entity/relationship modeling. That is, it is a characteristic of an entity class that “serves to qualify, identify, classify, quantify, or express the state of an entity”.⁴¹

Note the phrase “state of an entity”. Each attribute must be about the entity it is attributed to. If it is describing a related entity, it should be an attribute of that entity, not this one.

As with entity class names, attribute names must be common English names for the characteristics involved. Abbreviations and acronyms should be avoided. In general, it is not necessary to include the entity class name in the attribute name, but in some companies, standards dictate that the entity class name be inserted in front of at least the common attributes—as in for example, “Person Name” and “Person ID”.

In Figure 3-2, below, attributes of **Order** are “Order Number”, “Order Date”, and “(Total Value”. Attributes of **Line Item** are “Line Number”, “Quantity”, “Price”, “Delivery Date”, “/Extended Value”, and “/Order Number”. That is, the definition of the entity class **Line Item** is that it is any set of entities that have values for the attributes “Line Number”, “Quantity”, “Price”, “Delivery Date”, and “/Extended Value”.

| Line Item | Order |
| :--- | :--- |
| Line Number [1] | Order Number [1] |
| Quantity [1] | Order Date [1] |
| Price [1] | /Total Value [1] |
| Delivery Date [0..1] | |
| /Order Number [1] | |
| /Extended Value [1] | |

# Figure 3-2: Attributes

The “/” in front of various attributes in the Figure 3-2 is a UML symbol identifying a *derived attribute*. For example, for each instance of **Line Item**, the value of “/Extended Value” is determined by multiplying the value of that instance’s “Quantity” by the value of its “Price”. (“/Order Number” in **Line Item** and “/Total Value” in **Order** are described below (page 65), after a relationship is added.)