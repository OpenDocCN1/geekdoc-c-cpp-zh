
Data members of a class can be pointers to objects on the heap. Memory can be allocated in the class constructor or one of its functions and deleted in the destructor.

The ability to directly access computer memory by using pointers is one of the most powerful tools available to a C++ programmer.

## Q&A

Q. Why should I declare an object as const if it limits what I can do with it?

A. As a programmer, you want to enlist the compiler in helping you find bugs. One serious bug that is difficult to find is a function that changes an object in ways that aren’t obvious to the calling function. Declaring an object const prevents such changes.

Q. Java doesn’t have pointers. Why do I need them in C++?

A. For most tasks, you don’t. You can achieve the same results using other techniques. Java creator James Gosling felt that pointers were too error-prone for programmers, so he left the feature out of his language. Pointers in C++ are only completely necessary when working directly with hardware such as on a device driver. But once you master pointers, you’ll find you can do a lot with their power.

Q. Why do people have red eyes in photographs?

A. The camera’s bright flash reflects off the retinas, revealing the red color of blood vessels that nourish the eyes and giving pupils a demonic appearance.

Some cameras offer a “red eye reduction” feature that reduces this effect by firing two flashes—one before the picture is taken. The first flash causes the photo subject’s pupils to contract, minimizing the red-eye effect.

Pupils that appear white in a photo are a possible indicator of eye disease such as retinoblastoma, a highly treatable cancer if detected early. If a photo shows a white-eye effect, the subject should see an ophthalmologist to ensure the eyes are healthy.

## Workshop

We spent the past hour advancing your knowledge of pointers, and it is now time for you to answer a few questions and complete a couple of exercises to firm up that knowledge.

## Quiz

- 1. What keywords are used to allocate and release space from the heap in C++?
  - A. alloc and dealloc
  - B. public and private
  - C. new and delete

- 2. When is an object deleted (the destructor called) if you do not issue the delete yourself?
  - A. When the program ends
  - B. When the object's scope ends
  - C. Never

- 3. What is a pointer called that is used after a delete was performed on that pointer?
  - A. A null pointer
  - B. A stray pointer
  - C. A zero pointer

## Answers

- 1. C. new is used to allocate space on the heap and delete is used to release it.

- 2. B. When the scope for an object is exited, that object is automatically deleted. If an object is created in main() and not deleted by the programmer, when main() is exited, the destructor is called. The output from Listing 11.1 shows this happening.

- 3. B. A stray pointer. You don't really know what that memory location is being used for!

## Activities

- 1. Add a cat named Spooky to the HeapCreator program.

- 2. Modify the HeapAccessor program so that it does not use the points-to operator.

To see solutions to these activities, visit this book's website at http://cplusplus.codenhead.org.

## Creating References

### What You'll Learn in This Hour:

- What references are
- How references differ from pointers
- How to create and use references
- What the limitations of references are
- How to pass values and objects into and out of functions by reference

### What Is a Reference?

In the past 2 hours, you learned how to use pointers to manipulate objects on the heap and how to refer to those objects indirectly. References, the topic of this hour, give you almost all the power of pointers but with a much easier syntax.

A reference is an alias. When you create a reference, you initialize it with the name of another object, the target. From that moment on, the reference acts as an alternative name for the target, and anything you do to the reference is really done to the target.

You might read elsewhere that references are pointers, but that is not correct. Although references are often implemented using pointers, that is a matter of concern only to creators of compilers; as a programmer, you must keep these two ideas distinct.

Pointers are variables that hold the address of another object. References are aliases to an object.

## Creating a Reference

You create a reference by writing the type of the target object, followed by the reference operator &, followed by the name of the reference. References can use any legal variable name, but in this book all reference names are prefixed with r and the second letter is capitalized. So, if you have an integer variable named someInt, you can make a reference to that variable by writing the following:
int &rSomeRef = someInt;

This is read as “rSomeRef is a reference to an integer that is initialized to refer to someInt.” The Reference program in Listing 12.1 shows how references are created and used.

```
LISTING 12.1 The Full Text of Reference.cpp
1: #include <iostream>
2:
3: int main()
4: {
5:    int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne: " << intOne << "\n";
10:   std::cout << "rSomeRef: " << rSomeRef << "\n";
11:
12:   rSomeRef = 7;
13:   std::cout << "intOne: " << intOne << "\n";
14:   std::cout << "rSomeRef: " << rSomeRef << "\n";
15:   return 0;
16: }
```

Reference produces the following output:

```
intOne: 5
rSomeRef: 5
intOne: 7
rSomeRef: 7
```

On line 5, a local int variable, intOne, is declared. On line 6, a reference to an int, rSomeRef, is declared and initialized to refer to intOne. If you declare a reference but don’t initialize it, you get a compiler error. References must be initialized.

On line 8, intOne is assigned the value 5. On lines 9 and 10, the values in intOne and rSomeRef are displayed, and are the same because rSomeRef is simply the reference to intOne.

> The reference operator & is the same symbol as the one used for the address of operator. In this case, it is used in the declaration.
> 
> Remember, with pointers, an asterisk (*) in the declaration means that the variable is a pointer. When used in a statement, it is the indirection operator when used with pointers or the multiplication operator when used in a mathematical expression.

### Using the Address of Operator on References

If you ask a reference for its address, it returns the address of its target. That is the nature of references—they are aliases for the target.

The Reference2 program in Listing 12.2 demonstrates this concept.

```
LISTING 12.2 The Full Text of Reference2.cpp
1: #include <iostream>
2:
3: int main()
4: {
5: int intOne;
6: int &rSomeRef = intOne;
7:
8:
9: intOne = 5;
10: std::cout << "intOne: " << intOne << "\n";
11: std::cout << "rSomeRef: " << rSomeRef << "\n";
12:
13: std::cout << "&intOne: " << &intOne << "\n";
14: std::cout << "&rSomeRef: " << &rSomeRef << "\n";
15:
16: return 0;
17: }
```

Here's the output for the Reference2 program:

```
intOne: 5
rSomeRef: 5
&intOne: 0xbff012ff7c
&rSomeRef: 0xbff012ff7c
```

Once again, rSomeRef is initialized as a reference to intOne. This time the addresses of the two variables are displayed and they are identical. C++ gives you no way to access the address of the reference itself because it is not meaningful, as it would be if you were using a pointer or other variable. References are initialized when created and always act as a synonym for their target, even when the address of operator is applied.

For example, if you have a class called President, you might declare an instance of that class as follows:
President BarackObama;

You might then declare a reference to President and initialize it with this object:
President &Obama = BarackObama;

There is only one President; both identifiers refer to the same object of the same class. Any action you take on Obama will be taken on Barack Obama, as well.

Be careful to distinguish between the & symbol on line 6 of Listing 12.2, which declares a reference to int named rSomeRef, and the & symbols on lines 12 and 13, which return the addresses of the integer variable intOne and the reference rSomeRef.

Normally, when you use a reference, you do not use the address of operator. You just use the reference as you would use the target variable. This is shown on line 10.

Even experienced C++ programmers, who know the rule that references cannot be reassigned and are always aliases for their target, can be confused by what happens when you try to reassign a reference: What appears to be a reassignment turns out to be the assignment of a new value to the target.

This is demonstrated by the Assignment program in Listing 12.3.

LISTING 12.3 The Full Text of Assignment.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne\t= " << intOne << " \n";
10:   std::cout << "&rSomeRef\t= " << &rSomeRef << " \n";
11:   std::cout << "&intOne\t= " << &intOne << " \n";
12:   std::cout << "&rSomeRef\t= " << &rSomeRef << " \n";
13:
14:   int intTwo = 8;
15:   rSomeRef = intTwo; // not what you think!
16:   std::cout << "intOne\t= " << intOne << " \n";
17:   std::cout << "intTwo\t= " << intTwo << " \n";
```
