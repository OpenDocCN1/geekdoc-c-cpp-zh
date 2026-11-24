How do we access the components of a hierarchical structure such as this one? We build the accessing expressions (member selectors) for the members of the embedded **structs** from left to right, beginning with the **struct** variable name. Here are some expressions and the components they access:

| Expression | Component Accessed |
| :--- | :--- |
| machine.purchaseDate | Date struct variable |
| machine.purchaseDate.month | month member of a Date struct variable |
| machine.purchaseDate.year | year member of a Date struct variable |
| machine.history.lastServiced.year | year member of a Date struct variable contained in a struct of type Statistics |

FIGURE 10.6 is a pictorial representation of machine with values. Look carefully at how each component is accessed.

# QUICK CHECK

10.5.1 What do we call a data structure that is implemented by a **struct** that contains other **struct** types? (p. 486) 10.5.2 How would you write an expression to access the **hour** member of a **struct** that is itself a member, called **time**, of a **struct** variable called **date**? (pp. 486–488) 10.5.3 Why are hierarchical records useful? (pp. 486–488)

# 10.6 Unions

In FIGURE 10.3, we presented a diagram showing the four structured types available in C++. We have discussed **struct** types and now look briefly at **union** types.

In C++, a union is defined to be a struct that holds only one of its members at a time during program execution. Here is a declaration of a **union** type and a