
## Defining and Using an Elementary C++ class

The definition of a C++ class has a great deal of syntax involved with it—perhaps so much that it could overwhelm the student. So we are going to consider the syntax and its usage in small steps. Initially, we shall consider a class with the name FirstClass, which contains only one data member. It is very unlikely that any C++ class that describes a collection of programming objects will contain only one data member, but we initially set up such a class for the purpose of illustrating the basics of its syntax and usage. After using FirstClass to demonstrate some of the basics of a C++ class, we move over to another class, which will describe objects that are more useful for resolving a problem in mathematics. This program will declare a C++ class for Point objects from coordinate geometry in a plane. A point in a plane requires two numeric coordinates to define its position. Once the coordinates of a Point object are known, other results can be calculated, such as the distance between two points and the slope of a line segment that joins the two points.

When writing a definition of an elementary class in C++, we specify the keyword class, followed by the name of the class and an opening curly bracket. Inside the scope of the curly brackets we include the area headers—public: and private:—for the two distinct areas of the class definition. As stated in the previous chapter, the public area is typically reserved for methods of the class, and the private area for the data members. In fact, the public area may contain data members. But, data members in the public area would be visible generally in the program in which objects of the class are declared. This means that such data members would be functioning as global variables in the programs where their objects are found, and such usage is *strongly* discouraged. On the other hand, methods may be contained in the private area of a class definition without prejudice. In this case, they cannot be accessed from the surrounding code of the program in which objects of the class are declared. Such methods can only be invoked by other methods of the class. This technique allows the definition of supporting methods, which have limited applications within the other methods of the class. The definition of a class is terminated by its closing curly bracket followed immediately by a semicolon.

### 12.1 An Example of the Definition of a class

We will now consider a very simple first example of the definition and usage of a C++ class. Let us assume that a class named FirstClass has one data member of type int with the name nr. The purpose of this class is to maintain the nr data member, and this will be accomplished by updating and retrieving the value of the data member nr. Accordingly, this class will have two methods: one named putNr to update the data member, and one named getNr to retrieve the data member. The definition of the class is given immediately below.

```
class FirstClass {
    public:
        void putNr (int x) { nr = x; }
        int getNr () { return nr; }
    private:
        int nr;
};
```

This example follows the usual technique of defining the **public** area of the class prior to defining the **private**. However, some programmers define the **private** area in the first position.

Be aware that the definition of a class typically occurs in the so-called *global* area of the program's source code, following the `#include` compiler-directive statements and prior to any definitions of functions, including `main`. This is because the class definition is a specification rather than a declaration, and it needs to be available prior to any attempt to use it to declare a programming object.

The two methods are defined in a manner very similar to that for defining functions. In the example above, the two methods are given their full method definitions inside the definition of the class. As class definitions and method definitions become more complex, typically definitions of method prototypes are given inside the class definitions, and the full method definitions are given following the conclusion of the class definition. The method names of the headers of such full method definitions are preceded by the name of their class and the double-colon `::` scope-resolution operator. The revised class definition with these changes is given below.

```
class FirstClass {
public:
    void putNr (int);
    int getNr ();
private:
    int nr;
};
void FirstClass::putNr (int x) { nr = x; }
int FirstClass::getNr () { return nr; }
```

This version of the class definition is generally preferred because it gives a nice, clean, readable view of the organization of the class. In the first version of this class definition, readability is not really an issue because the scopes of the two methods are very brief. In general, brief method definitions are advised. However, some method definitions can be quite large, in which case they obscure the overall structure of the class if they are included within the class definition itself.

The two alternate definitions of the class FirstClass that are given above describe methods that are intended to be compiled as separate callable methods. Sometimes, especially in the cases of methods with very brief scopes, it is advisable to specify that such a method be expanded in-line as part of the compilation process prior to generating the executable code of the program. This approach is specified with the inline modifier, as shown on the two method specifications in this new definition of FirstClass.

```
class FirstClass {
    public:
        inline void putNr (int x) { nr = x; }
        inline int getNr () { return nr; }
    private:
        int nr;
};
```

The names of the two methods are intended to be concise indicators of what the methods are intended to do. In this example, the method names consist of a couple of words or abbreviations that are strung together. This nomenclature, known as Hungarian notation, strings the words and abbreviations together, capitalizing the initial letters of all but the first word. Using another notation the two methods of FirstClass would be named Put_Nr and Get_Nr, where the various words or abbreviations are joined by underscore marks. This is not an important point, except that Hungarian notation stands out a little from its surrounding program text, and it can save us a few keystrokes.

### 12.2 Instantiating an Object of a class and Accessing It Using the Dot (.) Operator

The class name is used in the invoking program to declare (instantiate) any objects of the class as needed. Once the objects are declared, the methods of the class may be invoked on behalf of each of the declared objects. Each method may be invoked on behalf of one object at a time. This is done in C++ code by giving the name of the object, followed by a dot (.) followed by the name of the method, and then its actual parameter list. This technique is shown on behalf of the FirstClass object A in the small main function below.

In this main, a FirstClass object named A is declared. Then the putNr method is invoked to provide a value of 5 to the data member nr of the class, as shown by the hard-coded numeric literal. This is followed by the invocation of the getNr method to provide the value of that data member to a cout statement. Note that this main requires #include statements for the iostream and cstdlib system libraries.

```
int main() {
    FirstClass A;
    A.putNr(5);
    cout << "Value of nr data member in A object is "
         << A.getNr() << endl;
    return EXIT_SUCCESS;
}
```

The full program would appear as follows.
