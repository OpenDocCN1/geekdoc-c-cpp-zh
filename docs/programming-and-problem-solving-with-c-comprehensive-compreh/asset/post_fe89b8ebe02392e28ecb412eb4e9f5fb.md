
```
class OrdPair
{
public:
   int First() const; // Returns first component of the pair
   int Second() const; // Returns second component of the pair
   void Print() const; // Outputs the pair
   OrdPair(int m, int n); // Constructor: creates ordered pair (n,n)
private:
   int first;
   int second;
};
```

- 16.1.3 Given the OrdPair class template from Question 16.1.2, write client code that declares three class objects named pair1, pair2, and pair3 that represent the ordered pairs (5, 6), (2.95, 6.34), and ('+', '#'), respectively, and prints the ordered pairs represented by pair1, pair2, and pair3. (pp. 832–834)
- 16.1.4 Given the OrdPair class template from Question 16.1.2, write function definitions for the member functions. (pp. 832–834)
- 16.1.5 What is a generic data type? (p. 831)
- 16.1.6 What is a class template? (p. 831)
- 16.1.7 What are the two limitations of the List ADT defined in Chapter 13 as discussed in this section? (pp. 830–831)
- 16.1.8 What is the concrete class known as once it is generated from a template class? (p. 833)
- 16.1.9 What mechanism is used in C++ to pass a reference parameter to a function that is as safe as passing a parameter by value? (p. 834)

## 16.2 Generic Functions

Sometimes when we are designing or testing software, we discover a need for a single algorithm that might be applied to objects of different data types at different times. We want to be able to describe this algorithm without having to specify the data types of the items being manipulated. Such an algorithm is often referred to as a generic algorithm. C++ supports generic algorithms by providing two mechanisms: function overloading and template functions.

- **Generic algorithm** An algorithm in which the actions or steps are defined but the data types of the items being manipulated are not.
- **Function overloading** The use of the same name for different functions, distinguished from each other by their parameter lists.

### Function Overloading

Function overloading is the use of the same name for different functions, as long as their parameter types are sufficiently different for the compiler to tell them apart. To see how it works, let’s look at an example.

Suppose we are debugging a program and want to trace its execution by printing the values of certain variables as the program executes. The variables we want to trace are of the following six data types: **int**, **char**, **float**, **double**, **short**, and **long**. We could create six functions with different names, such as **PrintInt**, **PrintFloat**, and so on, to output values of different types. Instead of forcing us to invoke different names for these similar functions, however, C++ lets us use function overloading to call them by the same name—**Print**:

```
void Print(int number)
{
    cout << "****Debug" << endl;
    cout << "Value is " << number << endl;
}

void Print(char character)
{
    cout << "****Debug" << endl;
    cout << "Value is " << character << endl;
}

void Print(float realValue)
{
    ...
}

void Print(double doubleValue)
{
    ...
}

...
// Etc.
```

The calls to these functions look like this:

```
Print(someInt);
Print(someFloat);
Print(someDouble);
```

We can think of **Print** as a generic algorithm in the sense that the algorithm itself—printing the string “****Debug” and then the value of a variable—is independent of the data type of the variable being printed. As we program, we have to use only one name for this algorithm (**Print**), even though there are really six distinct functions.

How does function overloading work? When the compiler encounters the function call

**Print** (someVar):

it compares the type of the actual argument with the types of the formal parameters of the six functions. If **someVar** is of type **int**, then the compiler generates code to call the **Print** function that has an **int** parameter. If **someVar** is of type **float**, then the compiler generates code to call the **Print** function that has a **float** parameter, and so forth.

As you can see, function overloading benefits the programmer by eliminating the need to come up with different names for functions that perform identical tasks on arguments of different data types. Despite the benefits of function overloading, in our **Print** function example we still had to supply six distinct function definitions. This entails a tedious amount of copy-and-paste work in an editor, and the resulting code is cluttered with nearly identical function definitions.

### Defining a Function Template Outside a Class

A cleaner way to solve this problem is to use template functions. We have already seen that this approach offers a way to implement the member functions of a template class. However, C++ doesn't restrict template functions to classes. They can be defined anywhere that we can define a normal function. Here we'll use the alternate keyword, **typename**, just to emphasize that **Print** doesn't have to be part of a class.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1121_0.png)

### Instantiating a Function Template

Given this **Print** function template, we can make function calls as follows:

```
Print<int>(sum);
Print<char>(initial);
Print<float>(angle);
```

In this code, the type name enclosed in angle brackets is the *template argument*. At compile time, the compiler generates (*instantiates*) three different functions, each of which is specialized for the particular template argument.

When the compiler instantiates a template, it literally substitutes the template argument for the template parameter throughout the function template, just as you would do with a search-and-replace operation in a word processor. For example, the first time the compiler encounters Print<float> in the calling code, it generates a new function by substituting float for every occurrence of

```
void Print(SomeType val)
{
    cout << "***Debug" << endl;
    cout << "Value is " << val << endl;
}
```

Here is the syntax template for a call to a template function:

### TemplateFunctionCall

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1122_0.png)

As you can see, the template argument list in angle brackets is optional. In fact, most programmers omit it. In that case, the compiler is said to deduce the template argument(s) by examining the function argument list.

For example, our earlier example of calling code using explicit template arguments would more likely be written as follows:

```
Print(sum); // Implicit: Print<int>(sum)
Print(initial); // Implicit: Print<char>(initial)
Print(angle); // Implicit: Print<float>(angle)
```

In this code, when the compiler encounters Print(sum), it looks at the data type of the function argument sum (which is int) and deduces that the template argument must be int. Therefore, the function call is to the Print<int> specialization of the template.

In some situations, however, the compiler cannot deduce the proper specialization of a function. For example, if the parameter is an object of a polymorphic class, the compiler doesn't know which subclass will be passed to the function at run time. Keep in mind that the compiler must be able to do all of the work to instantiate a generic function at compile time. If it can't deduce the specialization from the code, you must specify the type explicitly.

### QUICK CHECK

- 16.2.1 Write a function template for a value-returning function Thrice that receives a parameter of any simple type and returns three times that value. (p. 843)
- 16.2.2 Write calling code that calls Thrice (from Question 16.2.1) two times, once with an integer argument and once with a floating-point argument. (pp. 843–844)
- 16.2.3 What is a generic algorithm? (p. 842)
- 16.2.4 What is function overloading? (p. 842)
- 16.2.5 How does function overloading benefit the programmer? (p. 843)
- 16.2.6 How can function overloading be improved when the function body performs the same operations over many types? (p. 843)

## 16.3 Operator Overloading

In Chapter 14, we created a sorted linked list that contained items of class Entry. To accomplish this task, we had to rewrite the list algorithms using function ComparedTo rather than the relational operators. We can avoid that step by using another advanced feature of C++: operator overloading.

Here is the Date class from the last chapter enhanced with functions that overload the relational operators <, >, and ==. The function prototypes are shaded.
