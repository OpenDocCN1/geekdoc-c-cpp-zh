```
<< "", material is "" << sp.retrieveMaterial()
<< "", capacity is "" << sp.retrieveCapacity()
<< "" << endl;
return 0;
}
```

The output from executing this program is as follows.

Spoon length is 6, material is silver, capacity is 3

# 18.1.2 Overload and Copy Constructors Under Inheritance

Overload and copy constructors can be defined for Base classes and their Dependent classes. When these types of constructors are declared for a Base class, they may be explicitly used in the declarations of all constructors of the Dependent classes.

For example, the following overload constructor may be defined for the Flatware class

```
Flatware (int, char*);
```

and its full method definition,

```
Flatware::Flatware (int len, char* matl) // Overload Constructor
{ length = len;
material = new char [strlen(matl) + 1];
if (material != NULL)
strcpy (material, matl);
}
```

An overload constructor may also be defined for the Spoon class. If we wish to utilize the default constructor from the Flatware class, the overload constructor for the Spoon class would be specified implicitly in the definition of the default constructor for the Spoon class as follows.

```
Spoon (double);
```

And its full method definition would be