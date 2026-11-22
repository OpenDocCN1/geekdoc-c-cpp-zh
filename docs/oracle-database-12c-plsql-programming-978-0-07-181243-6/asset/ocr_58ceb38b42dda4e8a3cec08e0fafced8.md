```
41      dbms_output.put_line(lv_objs(i).to_string);
42   END LOOP;
43   END;
44  /
```

The anonymous block prints the following to console:

```
[Harry Potter 1] [Harry Potter]
[Harry Potter 1] [Hermione Granger]
[Harry Potter 1] [Ron Weasley] [Sorcerer's Stone]
[Harry Potter 1] [Severus Snape]
[Harry Potter 2] [Hermione Granger]
[Harry Potter 4] [Cedric Diggory]
[Harry Potter 5] [Harry Potter]
[Harry Potter 5] [Luna Lovegood]
```

The object1 instance variable is constructed by calling the subtype. The subtype instance is then added to the collection of the base type. It is also passed as an actual argument to the base type ORDER member function and the local swap procedure. In both cases the subtype masqueraded as the base object type.

Subtypes are a combination of the base class code and subclass code. The base object body code acts on the subclass attributes when a subclass initializes them. The subclass-specific methods act on the subclass-only components. You can also call any method from your parent class to work with attributes stored there. Together you get the attributes and behaviors of the base class and subclass. You isolate subtypes by using the IS OF (object) in an IF block.

The anonymous block implicitly travels all elements of the nested table as their native type. This is more or less what you accomplish by calling the TREAT function in a query. The TREAT function constructs a transient object instance from a persistent object CONSTRUCTOR function. You create the CONSTRUCTOR function when you store the object in a table. Reading the object from the table requires you to create an instance of the object at runtime, as shown in the sidebar “Trick-or-Treating with Persistent Object Types” earlier in the chapter.

Subtypes are implicitly cast at runtime. This means they behave the same as transient object types. The following creates a table using the ORDER_COMP supertype:

```
SQL> CREATE TABLE harry_potter
2   (harry_potter_id NUMBER
3   , character_role ORDER_COMP );
```

You can then insert both a superclass and a subclass into the harry_potter table:

```
SQL> INSERT INTO harry_potter VALUES
2   (1, order_subcomp('Ron Weasley','Harry Potter 1','Sorcerer's Stone'));
SQL> INSERT INTO harry_potter VALUES
2   (1, order_comp('Hermione Granger','Harry Potter 1'));
```

These insert the following raw data, which you can query with

```
SQL> COLUMN character_role FORMAT A68
SQL> SELECT character_role
2   FROM harry_potter;
```