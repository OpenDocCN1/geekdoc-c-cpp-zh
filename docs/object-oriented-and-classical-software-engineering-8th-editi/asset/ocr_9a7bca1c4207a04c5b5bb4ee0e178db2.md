# FIGURE 7.31 UML aggregation example.

![](bbox=[0.07, 0.12, 0.91, 0.35])

Association refers to a relationship of some kind between two apparently unrelated classes. For example, there seems to be no connection between a radiologist and a lawyer, but a radiologist may consult a lawyer for advice regarding a contract for leasing a new MRI machine. Association is depicted using UML in Figure 7.32. The nature of the association in this instance is indicated by the word consults. In addition, the solid triangle (termed a navigation triangle in UML) indicates the direction of the association; after all, a lawyer with a broken ankle might consult a radiologist.

In passing, one aspect of Java and C++ notation, like that of other object-oriented languages, explicitly reflects the equivalence of operation and data. First, consider a classical language that supports records; C, for example. Suppose that record_1 is a struct (record) and field_2 is a field within the class. Then, the field is referred to as record_1.field_2. That is, the period . denotes membership within the record. If function_3 is a function within a C module, then function_3 ( ) denotes an invocation of that function.

In contrast, suppose that AClass is a class, with attribute8 and method8. Suppose further that ourObject is an instance of AClass. Then the field is referred to as ourObject.attribute8. Furthermore, ourObject.method8 ( ) denotes an invocation of the method. Hence, the period is used to denote membership within an object, whether the member is an attribute or a method.

The advantages of using objects (or, rather, classes) are precisely those of using abstract data types, including data abstraction and procedural abstraction. In addition, the inheritance aspects of classes provide a further layer of data abstraction, leading to easier and less fault-prone product development. Yet another strength follows from combining inheritance with polymorphism and dynamic binding, the subject of Section 7.8.

# FIGURE 7.32 UML association example.

![](bbox=[0.21, 0.83, 0.66, 0.93])