
displays to the user by category (Dice or Cards) a list of each type of game, and the name of the game. For card games, this program should also display the method of winning.

- 3. Write a C++ program that allows the user to select a geometric figure for which the area and perimeter are to be displayed. Initially, the program should ask the user to select a type of figure. Then, it should ask the user to enter the numeric values for calculating the area and perimeter of the figure. For example, for a circle, the radius is required; for a square, the length of a side is required; for a rectangle, the lengths of two adjacent sides; and so on. After this input is complete, the program will calculate and display the area and perimeter of the selected figure. This program should be written using Polymorphism/Delegation.

- 4. Write a C++ program that provides a small hand calculator for the user. The user is expected to enter an operand, an operator, i.e., +, -, *, or /, the second operand, and finally the equals sign, which will display the answer to the user.

## Template Classes

### 19.1 Declaration and Usage of a Template class

Template classes are very similar in their intent to template functions. Their purpose is to provide a single class definition for multiple parallel usages which would otherwise require multiple class definitions. In general, the definitions of the classes would have the same data members and the same methods, but parameter types, return types and constants differ from one usage to another. Template functions are simpler because their variations involve only parameter type and return type as placeholders, and of course, they involve only one function definition. (For a more detailed discussion of this, see section 9.3.7.) The syntax using the angle brackets is also present in the definitions of template classes. Aside from the specifics of the angle-bracket usage, the structure and organization of template classes is the same as it is for C++ classes in general. So we will turn to examine two separate template classes in two separate programs. The first template class will use only the class keyword, which indicates the variable types and return-types. The second will also use the variable-type keywords, i.e., int, double, char, and so forth, to indicate substitutions of constants.

### 19.1.1 First Example of a Template class

The first program, which is very simple, constructs a template class that has two methods. One, FindMax, serves as a constructor of an object (which accepts as a parameter one of the two values to be compared). The other, named produceMax, will find the maximum of two like values. The method produceMax will accept as a parameter the other value to be compared. The variable type of these values is substituted into the occurrences of the template placeholder MAXTYPE. So if you consider MAXTYPE to be a stand-in for a variable type, you can follow through definitions of the class and its method. Initially, we see the line template <class MAXTYPE> on the line prior to the class syntax, which defines the name of the class as FindMax. In the body of the class definition, we see four occurrences of the placeholder MAXTYPE. Also, we see that the full definition of the FindMax method is given following the end of the class definition. We see that this definition is also preceded by the header line template <class MAXTYPE>. The return-type of the function is also specified as MAXTYPE. However, the class name is given as FindMax<MAXTYPE>. This will be the class name used when we instantiate an object in the using program below. There we see the declaration FindMax<int> B(10); Subsequently, the method produceMax is invoked in the same fashion as any other method invocation.

```cpp
#include <iostream>
using namespace std;

template <class MAXTYPE>
class FindMax {
public:
FindMax (MAXTYPE z)
{q = z;}

MAXTYPE produceMax (MAXTYPE x);
private:
MAXTYPE q;
};

template <class MAXTYPE>
MAXTYPE FindMax<MAXTYPE>::produceMax (MAXTYPE x) {
return (q > x) ? q : x;
}

int main () {
int a = 9; FindMax<int> B(10); int c;
c = B.produceMax (a);
cout << c << endl;

double d = 0.866; FindMax<double> E (3.14); double f;
f = E.produceMax (d);
cout << f << endl;
return 0;
}
```

The output from the execution of this program is shown below.

```
10
3.14
Press any key to continue
```

### 19.1.2 Second Example of a Template class

The second example program, which is below, includes a template class that is used to instantiate two different objects of the class. We will work with the definition of the class and other pieces of code before we examine the entire program as a unit.

The name of the class is AddNumbersTemplate, as shown in its class definition statement. The class definition includes a prefix template clause followed by a scope enclosed by angle-brackets <>, which encloses a list of parameters. The first parameter within the angle-brackets is preceded by the keyword class. This parameter provides a placeholder for a variable type or a return-type. In this case, the placeholder is the term THETYPE. More than one such type placeholder can be supplied as required. This placeholder is terminated by a comma and is followed by the keyword int. This keyword indicates that the following parameter is a placeholder for an int constant. As you can see, two such placeholders for int constants are provided for the definition of this template class.

The placeholder THETYPE is used throughout the scope of this class definition, first as the variable type of the two data members, and second in the method definitions, THETYPE is used as the parameter type of one method and as the return-type of two others. This template class requires only one placeholder for variable types and return-types. However, additional placeholders for types may be defined within the angle-brackets as required.

There are four methods defined for the AddNumbersTemplate class. Three of them are very brief methods and are completely defined within the scope of the class definition. However, only the prototype of the method with the longest scope is defined within the scope of that class. That method, DisplayAnswer, is fully defined subsequent to the class definition. There are two other parameters within the scope of the angle brackets, both of which give the names of placeholders for int constant values, namely WSIZE and WPRECIS. These placeholder names do not happen to be used in the class definition itself, but they will be used within the scope of the full definition of the DisplayAnswer method.

```cpp
template <class THETYPE, int WSIZE, int WPRECIS>
class AddNumbersTemplate {
private:
    THETYPE ct, sum;
public:
    AddNumbersTemplate ( ) { sum = ct = 0; }
    THETYPE GetSum ( ) { return sum; }
    THETYPE GetCt ( ) { return ct; }
    void DisplayAnswer (THETYPE);
};
```

Subsequent to the definition of the template class is the full method definition of the DisplayAnswer method, which is shown below. This method definition illustrates all of the requirements of a full template method definition, which is made outside of the scope of a class definition. You will observe that the first line of the method definition is a repetition of the template prefix line as shown above in the definition of the template class. The second and third lines are the method header, which is initiated with the method's return-type, followed by a space separator, then the class name, then the names of the three placeholders enclosed in angle-brackets, and then the double-colon (::) scope resolution operator. This configuration AddNumbersTemplate<THETYPE, WSIZE, WPRECIS> is the formal name of the class for all further references in the text of the program. Following the double-colon (::) operator is the name of the method and its parameter list. Subsequently, all three placeholders are used in the body of this method, including its parameter list and its scope.

```cpp
template <class THETYPE, int WSIZE, int WPRECIS>
void AddNumbersTemplate<THETYPE, WSIZE,
WPRECIS>::DisplayAnswer(THETYPE x)
{
++ct; sum += x;
cout << "Running sum = " << GetSum ()
<< " running count = " << GetCt ()
<< " setw (WSIZE) <= setprecision (WPRECIS)"
<< " running average = "
<< (float) GetSum () / GetCt () << endl;
}
```
