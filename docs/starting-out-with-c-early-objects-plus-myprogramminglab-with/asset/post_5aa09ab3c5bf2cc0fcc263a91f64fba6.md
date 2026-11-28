
all the numbers in the array. Demonstrate the use of the function in a program that asks the user to enter an array of numbers and prints its sum.

## 5. Recursive Multiplication

Write a recursive function that accepts two arguments into the parameters x and y. The function should return the value of x times y. Remember, multiplication can be performed as repeated addition:

```
7 * 4 = 4 + 4 + 4 + 4 + 4 + 4 + 4 + 4
```

## 6. Recursive Member Test

Write a recursive Boolean function named isMember. The function should accept three parameters: an array of integers, an integer indicating the number of elements in the array, and an integer value to be searched for. The function should return true if the value is found in the array, or false if the value is not found. Demonstrate the use of the function in a program that asks the user to enter an array of numbers and a value to be searched for.

## 7. String Reverser

Write a recursive function that accepts a string as its argument and prints the string in reverse order. Demonstrate the function in a driver program.

## 8. Ackermann's Function

Ackermann's function is a recursive mathematical algorithm that can be used to test how well a computer performs recursion. Write a function A(m, n) that solves Ackermann's function. Use the following logic in your function:

```
if m = 0 then return n + 1
if n = 0 then return A(m-1, 1)
Otherwise, return A(m-1, A(m, n-1))
```

Test your function in a driver program that displays the following values:

- A(0, 0) A(0, 1) A(1, 1) A(1, 2) A(1, 3) A(2, 2) A(3, 2)

## 9. Prefix to Postfix

Write a program that reads prefix expressions and converts them to postfix. Each prefix expression should be entered on a separate line. The program should keep reading prefix expressions and converting them to postfix until a blank line is entered.

## 10. Prefix to Infix

Write a program that reads prefix expressions and converts them to infix. The infix expressions should be fully parenthesized to show the order of application of the operators. Each prefix expression should be entered on a separate line. The program should keep reading prefix expressions and converting them to infix until a blank line is entered.

## 11. Ancestral Trees

Assume the following arrays are globally defined.

```
const string people[] = {"Al", "Beth", "Bob", "Carol", "Chuck",
"Candy", "Cain", "Debbie", "Doug",
"Diane", "Wayne", "Delores", "Dwight"
};
const string mother[] = {"Beth", "Carol", "Charity", "Debbie",
"Diane", "", "", "Delores"
};
const string father[] = {"Bob", "Charley", "Cain", "Douglas",
"Wayne", "", "Dwight"
};
const int mom[] = {1, 3, 5,
7, 7, 9, -1, 11, -1, -1, -1, -1, -1, -1};
const int pop[] = {2, 4, 6, 8, 10, -1, 12, -1, -1, -1, -1, -1, -1};
```

The people array establishes a correspondence between a name and its position in the array: Al is assigned the index 0, Beth is assigned the index 1, and so on. The mother and father arrays specify parental information. Al, who has index 0, has Beth (mother[0]) for his mother and Bob (father[0]) for his father. Similarly, the mother and father of Beth are Carol and Charley respectively. The mother and father of Candy (index 5) are not known, so they are indicated by empty strings.

The mom and pop arrays give the same information in integer rather than string format. Values of -1 denote unknown information. For example, the mother of the person at index 4 has index mom[4] = 9, and the father has index pop[4] = 10.

The ancestral lineage of a person is a list that begins with that person, and includes all of his or her ancestors. For example, the ancestral lineage of Al (index 0) is given by the people array, while the ancestral lineage of Cain (index 6) is Cain, Delores, Dwight.

Write a function void ancestors(int index) that prints a list of names that comprises the ancestral lineage of the person with the given index.

## CHAPTER 15 Polymorphism and Virtual Functions

| 15.1 Type Compatibility in Inheritance Hierarchies | 15.4 Focus on Object-Oriented Programming: Composition versus Inheritance |
| --- | --- |
| 15.2 Polymorphism and Virtual Member Functions | 15.5 Secure Encryption Systems, Inc., Case Study |
| 15.3 Abstract Base Classes and Pure Virtual Functions | 15.6 Tying It All Together: Let's Move It |

### 15.1 Type Compatibility in Inheritance Hierarchies

> Objects of a derived class can be used wherever objects of a base class object are expected.

#### Hierarchies of Inheritance

As you learned in Chapter 11, it often makes sense to create a new class based on an existing class if the new class is a special version of the existing one. The derived class can then itself serve as the base class for other classes, resulting in an inheritance hierarchy. For example, in Chapter 11, we used the process of inheritance to create a hierarchy of several classes: Person, Student, Faculty, and Faculty. The relationship of inheritance is normally depicted using rectangles to represent the classes and arrows pointing from the derived class to the base class, as shown in Figure 15-1.

This hierarchy may of course be extended. For example, the Student class might itself be used as a base class for two other derived classes, CSStudent and RSStudent. These last two classes might be used to represent a type of student that commutes and another type of student that is resident on campus.

#### Figure 15-1

![](img/9245f44394d422ccff065269d9e9978e_960_0.png)

#### Type Compatibility in Inheritance

Certain type compatibility relationships hold among different classes in an inheritance hierarchy. Because objects in an inheritance hierarchy are commonly accessed through pointers, we state these rules in terms of pointers:

- A derived class pointer can always be assigned to a base class pointer. This means that base class pointers can point to derived class objects.
- A type cast is required to perform the opposite assignment of a base class pointer to a derived class pointer. An error may result at run time if the base class pointer does not actually point to a derived class object.

Let us illustrate the use of these rules with a simple example.

```
class Base
{
public:
    int i;
    Base(int k){i = k;}
};
class Derived : public Base
{
public:
    double d;
    Derived(int k, double g) : Base(k){ d = g ; }
};
```

The first rule says we can assign derived class pointers to base class pointers. Thus we can write:

```
Base *pb1 = pd;
Base *pb2 = new Derived(7, 11.5);
```

The second rule says we can assign a base class pointer to a derived class pointer if we use a type cast. Thus we can write:

```
Derived *pd1 = static_cast<Derived *>(pb);
```

This assignment leaves pd1, (which is a pointer to Derived) pointing to a Derived class object, and allows subsequent accesses to Derived class members through pd1 to execute correctly:

```
cout << pd1->d;
```

Consider now the scenario in which a Base class pointer pb pointing to a Base class object is assigned to a Derived class pointer using a type cast.

```
pd = static_cast<Derived *>(pb);
```

The statement compiles correctly, but when it is executed, it leaves a Derived class pointer pointing to a base class object. A subsequent member access to Derived class members through pd will cause a runtime error:

```
cout << pd->d; // Error
```

The error occurs because the Base class object pointed to by pd does not have a member d.

These types of compatibility rules hold even for deep inheritance hierarchies. For example, if as in Figure 15-1 Person is a base class for Faculty which is in turn a base class for TAFaculty, then you can assign a TFaculty pointer to a Person pointer:

```
TFaculty *pTF = new TFaculty(name, disc);
Person *p ;
p = pTF;
```

The assignment in the reverse direction, however, requires a type cast:

```
pTF = static_cast<TFaculty *>(p);
```

To give further illustration of these concepts, consider the following program which uses modified versions of classes first encountered in Section 12 of Chapter 11.

### Contents of Inheritance4.h

```
1 #include <string>
2 using namespace std;
3
4 enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
5 enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };
6
7 class Person
8 {
9   protected:
10    string name;
11  public:
12    Person() { setName(""); }
13    Person(string pName) { setName(pName); }
14    void setName(string pName) { name = pName; }
15    string getName() const { return name; }
16 };
