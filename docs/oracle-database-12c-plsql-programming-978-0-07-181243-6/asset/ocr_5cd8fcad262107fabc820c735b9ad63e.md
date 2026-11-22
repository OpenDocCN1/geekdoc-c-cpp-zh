```
RETURN self.name;
END get_name;
/* Setter for a new copy of the object type. */
MEMBER FUNCTION set_name (name VARCHAR2)
RETURN hobbit IS
lv_hobbit HOBBIT;
BEGIN
lv_hobbit := hobbit(name);
RETURN lv_hobbit;
END set_name;
/* Prints a salutation of the object type's attribute. */
MEMBER FUNCTION to_string RETURN VARCHAR2 IS
BEGIN
RETURN 'Hello ' || self.name || '!'; 
END to_string;
END;
/
```

Lines 3 through 8 define the default (or no parameter) constructor for the hobbit object. Note on line 4 how a local instance of the hobbit object is created and assigned to a local variable. Line 6 then assigns the local instance of the hobbit object (the lv_hobbit variable) to self, which is the Oracle equivalent of this in Java and means the object instance. That's why the return statement of constructor functions differs from the return statement of other functions. Constructor functions return instances of the object, not a local variable or literal value.

You may have noticed that the default constructor calls the override constructor with a default “Sam Gamgee” string when creating the local hobbit object instance. The override constructor allows the user to provide the name for the object instance, like the set_name function (a setter method, which sets attributes of the object instance) that returns a new instance of the hobbit object. The hobbit object type also has a get_name function (or a getter method, which gets the value of attributes of the object instance). Lastly, the hobbit class provides a to_string method that prints the value of the object instance with a salutation.

You can now call the object like so with the default constructor and print a salutation to the object instance’s hobbit:

```
SQL> COLUMN salutation FORMAT A20
SQL> SELECT hobbit().to_string() AS "Salutation"
  2 FROM dual;
```

The SELECT list contains a call to the overriding constructor function of the hobbit object type, and it passes the object instance to the to_string instance method, which prints the default salutation. This is called chaining component calls and is made possible by the component selector (or period) that lets you call any method of the object instance.

It prints

![](bbox=[0.1, 0.97, 0.4, 1.0])