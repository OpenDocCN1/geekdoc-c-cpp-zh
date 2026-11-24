**Key** A member of a class whose value is used to determine the logical and/or physical order of the items in a list.

If a list cannot contain items with duplicate keys, we say that it has unique keys. (See **FIGURE 13.2**.) This chapter deals with both unsorted lists and lists of elements with unique keys, sorted from smallest to largest key value. The items on the list can be of any type, atomic or composite. In the following discussion, “item,” “element,” and “component” are synonyms; they refer to what is stored in the list.

# QUICK CHECK

![](bbox=[0.463, 0.323, 0.523, 0.366])

+   - **13.1.1** What are the three main properties of a list? (p. 664)
+   - **13.1.2** What type can the elements of a list be? (p. 664)

# 13.2 The List as an Abstract Data Type

In this section, we will design a List ADT, which we implement as a general-purpose class in the next section. Let’s think about this structure in terms of a to-do list. Before we begin to think about which operations we might need, however, we must ask an important question: For whom are we designing the ADT? We may be designing it for ourselves to keep in our library of classes. We may be designing it for others to use in a team project. In our discussion, we use the terms “client” and “user” interchangeably, as we sometimes think of them as referring to the people writing the software that uses the class, rather than the software itself.