
## Chapter 14
Linear Structures

> It does not come to me in quite so direct a line as that; it takes a bend or two, but nothing of consequence.
> — Jane Austen, *Persuasion*, 1818

The Stack, Queue, and Vector classes introduced in Chapter 5 are examples of a general category of abstract data types called linear structures, in which the elements are arranged in a linear order. This chapter looks at several possible representations for these types and considers how the choice of representation affects efficiency.

Because the elements in a linear structure are arranged in an array-like order, using arrays to represent them seems like an obvious choice. Indeed, the CharStack class presented in Chapter 12 is implemented using an array as the underlying representation. Arrays, however, are not the only option. Stacks, queues, and vectors can also be implemented using a linked list much like the one used to implement the editor buffer in Chapter 13. By studying the linked-list implementation of these structures, you will increase your understanding not only of how linked lists work but also of how you can apply them in practical programming contexts.

This chapter has another purpose as well. As you know from Chapter 5, the collection classes—unlike the CharStack class from Chapter 12—aren't limited to a single data type. The actual Stack class allows the client to specify the type of value by providing a type parameter, as in Stack<int> or Stack<Point>. So far, however, you have only had a chance to use parameterized types as a client. In this chapter, you will learn how to implement them.

### 14.1 Templates

In computer science, being able to use the same code for more than one data type is called polymorphism. Programming languages implement polymorphism in a variety of ways. C++ uses an approach called templates, in which the programmer defines a common code pattern that can then be used for many different types. The collection classes from Chapter 5 depend on the C++ template facility, which means that you need to understand how templates work before you can appreciate the underlying implementation of the collection classes.

Before describing templates in detail, it helps to go back and review the concept of overloading, which was introduced in Chapter 2. Overloading allows you to define several functions with the same name as long as those functions can be distinguished by their arguments. Given a particular function call, the compiler can look at the number and types of the arguments and choose the version of the function that matches that signature.

As an example, you can use the following code to define two versions of a function named max—one for integers and one for floating-point values—that returns the larger of two arguments:

```
int max(int x, int y) {
    return (x > y) ? x : y;
}
```

```
double max(double x, double y) {
    return (x > y) ? x : y;
}
```

The body of each of these functions is exactly the same. The only thing that changes is the argument signature. If a client writes

```
max(17, 42)
```

the compiler notes that both arguments are integers and therefore issues a call to the integer version of the max method, which returns an int as its result. By contrast, calling

```
max(3.14159, 2.71828)
```

generates a call to the floating-point version, which returns a double.

Templates make it possible to automate the overloading process in situations where the code is identical except for the types involved. In C++, you can combine the earlier definitions of the max function into a single template definition, as follows:

```
template <typename ValueType>
ValueType max(ValueType x, ValueType y) {
    return (x > y) ? x : y;
}
```

In this definition, the identifier ValueType is a placeholder for the argument type used in the call to max. The typename keyword tells the C++ compiler that this placeholder represents the name of a type, which enables the compiler to interpret that identifier correctly.

Once you have defined this template function, you can use it with any of the primitive types. For example, if the compiler encounters the function call

```
max('A', 'Z')
```

it automatically generates a character version of max that looks like this:

```
char max(char x, char y) {
    return (x > y) ? x : y;
}
```

The compiler can then insert a call to this newly created version of max, which will correctly return the character 'Z' as the value of the expression max('A', 'Z').

The template version of the max function works with any data type that defines the > operator. For example, if you extend the Rational class as described in exercise 7 from Chapter 6 so that it includes the comparison operator, you could immediately use max to choose the larger of two Rational objects. The template facility means that making max work for new types essentially comes for free.

There is, however, some need for caution. Given the compiler that runs on my machine, calling

```
max("cat", "dog")
```

![](img/0b1a45d6f24e03accf8c3b950de16661_623_0.png)

happens to return "cat", which seems contrary to logic. The problem here is that the literals "cat" and "dog" are C strings rather than C++ strings, which means that they are pointers to characters. The C++ compiler therefore generates the more-or-less useless function

```
char *max(char *x, char *y) {
    return (x > y) ? x : y;
}
```

which returns the address of the C string stored at the higher address in memory. If the compiler stores the characters in "cat" at higher addresses than the characters in "dog", then "cat" will be returned as the maximum. To use the string comparison operators defined for C++ strings, you would need to write this call as

```
max(string("cat") , string("dog"))
```

which correctly returns the C++ string "dog".

It is interesting to note that using the template facility doesn't actually save any space in the compiled program over the alternative strategy of defining individual overloaded versions of the functions. Whenever the compiler encounters an application of a template function to a type that it hasn't yet seen, it generates an entirely new copy of the function body that works for that type. Thus, if you use the max function on ints, doubles, chars, strings, and Rationals all in the same program, the compiler will generate five copies of the code, one for each type. This implementation strategy underscores why the word template is so appropriate. In C++, you are not defining a single function that works with more than one type, but are instead providing a pattern from which the compiler can generate specially tailored versions whenever it needs them.

The fact that the compiler needs to create multiple copies of the template code has an important implication for you as a programmer. In C++, the compiler must have access to the template implementation when it encounters a call to a template function. The prototype, by itself, is not enough. This restriction means that one cannot separate the interface and implementation of a template function in the way that the programs in this book have ordinarily put prototypes in the .h file and the corresponding implementations in the .cpp file. If you want to export a template function as part of a library, the implementation must be available to the compiler when the .h file is read. As this book has done with the private section of classes, it is possible to hide those details in a separate file that appears in an #include line within the .h file, but it makes sense to defer the details of that strategy to the following section, when you'll have a chance to implement your first template class.

### 14.2 Defining stacks as a template class

The CharStack class in Chapter 12 defines the relevant operations that all stacks require, but is limited because it can only store elements of type char. To gain the flexibility of the library version of the Stack class, it is necessary to reimplement Stack as a template class, which is a class that uses the C++ template facility so that it works with any data type.

Changing a non-template class into a template one involves some simple syntactic changes. For example, if you want to replace the CharStack class from Chapter 12 with a general Stack template, you begin by replacing the name CharStack with Stack and then add the following line before the class definition:

```
template <typename ValueType>
```

The template keyword indicates that the entire syntactic unit that follows this line—in this case the class definition—is part of a template pattern that can be used for many different values of the ValueType parameter. In the class definition that follows, you use the placeholder name ValueType wherever you need to refer to the type of element being stored. Thus, as you convert the CharStack class definition to a more general template form, you replace every occurrence of char in the prototypes for push, pop, and peek with ValueType. The updated version of the stack.h interface appears in Figure 14-1. As in the other interfaces you've seen, the private section of the class is stored in a separate stackpriv.h file, as shown in Figure 14-2 on page 618.

The stackpriv.h file in Figure 14-2 includes the necessary definitions of the copy constructor and the assignment operator to make it possible to copy the data in a stack. This version of the stackpriv.h file makes it illegal to copy one stack to another. As discussed in section 12.4, you can also write code to make a deep copy of the stack, so that the copy stack does not share data with the original one. This code is somewhat intricate and is best copied from the examples in Chapter 12. You will have a chance to implement deep copying in the exercises.
