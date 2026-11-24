```
case 1: return (aStudent.courseGrade == D);
case 2: return (aStudent.courseGrade == C);
case 3: return (aStudent.courseGrade == B);
case 4: return (aStudent.courseGrade == A);
}
```

# More About Struct Declarations

To complete our initial look at C++ structs, we give a more complete syntax template for
a struct type declaration:

# StructDeclaration

![](bbox=[0.08, 0.29, 0.32, 0.37])

As you can see in the syntax template, two items are optional: TypeName (the name of the
struct type being declared) and VariableList (a list of variable names between the right
brace and the semicolon). Our examples thus far have declared a type name but have not
included a variable list. The variable list allows you not only to declare a struct type, but
also to declare variables of that type, all in one statement. For example, you could write

```
struct StudentRec
{
    string firstName;
    string lastName;
    ...
};

StudentRec firstStudent;
StudentRec student;
```

more compactly in the form

```
struct StudentRec
{
    string firstName;
    string lastName;
    ...
} firstStudent, student;
```

In this book, we avoid combining variable declarations with type declarations, preferring
to keep the two notions separate.

If you omit the type name but include the variable list, you create an anonymous
type:

```
struct
{
    int firstMember;
    float secondMember;
} someVar;
```