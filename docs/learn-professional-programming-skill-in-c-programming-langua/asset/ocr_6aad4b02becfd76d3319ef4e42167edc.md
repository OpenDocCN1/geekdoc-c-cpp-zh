declared in a separate program, and then we include them using the preprocessor directive “#include” whenever we want to use them in our program. When structures are declared at the top of the program or in a separate file then they are called global structures. We can access global structures anywhere in the program. When structures are declared within the body of any function or a block then they are called local structures. The local structures are local to the function or block in which they are declared. We cannot access local structures outside from that function or block in which they are declared. Following is the general declaration of a structure:

```
struct Structure_name
{
Datatype member_data_1;
Datatype member_data_2:
.
.
.
Datatype member_data_n;
};
```

When we declare a structure then it becomes a new data type. We can create or declare variables from this new data type like ordinary variables. When we declare variables from a structure then they are called structure variables.

# Declaration of Structure Variables

Structure variables are used to store and retrieve data from a structure. The structure variables are declared from a structure and they are similar to ordinary variables but the main difference is that an ordinary variable contains a single attribute and store the data about a single attribute at a time while a structure variable is a user-defined variable that contains one or more attributes and it stores data about one or more attributes at a time. The attributes of a structure variable means member data and member functions of a structure. Each member data and each member function of a structure are the attributes of a structure variable. When we declare a structure variable from a structure then a complete structure of the structure body is created for the declared structure variable in