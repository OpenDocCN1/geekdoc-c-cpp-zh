

```
else
   cout << "match is less than or equal to cigar" << endl;

pB1 = boxes;        // Set to address of array
boxes[2] = match;   // Set 3rd element to match

// Now access through pointer
cout << "Volume of boxes[2] is " << (pB1 + 2)->volume() << endl;
return 0;
}
```

When you run the example, the output looks something like this:

```
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Address of cigar is 00B3FASC
Volume of cigar is 40
match is less than or equal to cigar
Volume of boxes[2] is 1.21
```

The address for cigar is likely to be different on your PC.

## How It Works

The only change to the class isn't of great substance. I modified the `compare()` function to accept a pointer to a `CBox` object as an argument. You have an `if` statement in the function that guards against the possibility for the argument to be `nullptr`. `compare()` is defined as `const` because it doesn't alter the object. The `main()` function merely exercises pointers to `CBox` type objects in various, rather arbitrary, ways.

Within `main()`, you define two pointers to `CBox` objects after declaring an array, `boxes`, and the `CBox` objects `cigar` and `match`. The first, `pB1`, is initialized with the address of the cigar object, and the second, `pB2`, is initialized to `nullptr`. All of this uses the pointer in exactly the same way you would use a pointer to a basic type. The fact that you are using a pointer to a class type makes no difference.

You use `pB1` with the indirect member access operator to generate the volume of the object pointed to, and the result is displayed. You then assign the address of `match` to `pB2` and use both pointers in calling the compare function. Because the parameter for `compare()` is a pointer to a `CBox` object, the function uses the indirect member selection operator to call the `volume()` function for the argument.

To demonstrate that you can use address arithmetic on the pointer `pB1` when using it to select a member function, you set `pB1` to the address of the first element of the `CBox` array, `boxes`. In this case, you select the third element of the array and calculate its volume. This is the same as the volume of `match`.

You can see from the output that there were seven constructor calls, five for the `boxes` array, plus one each for the objects `cigar` and `match`. Overall, there's virtually no difference between using a pointer to a class object and using a pointer to a primitive type, such as `double`.

## References to Class Objects

References really come into their own when they are used with classes. As with pointers, there is no difference between the way you define and use references to class objects and the way in which you have already defined and used references to variables of primitive types. To define a reference to the object cigar, for instance, you would write this:

```
CBox& rcigar {cigar}; // Define reference to object cigar
```

To use a reference to calculate the volume of the object cigar, you would just use the reference name where the object name would otherwise appear:

```
cout << rcigar.volume(); // Output volume of cigar thru a reference
```

As you may remember, a reference acts as an alias for the object it refers to, so the usage is exactly the same as using the original object name.

## Implementing a Copy Constructor

References are of major importance in the context of parameters and return values in functions, particularly class member functions. Let's return to the copy constructor as a first toe in the water. For the moment, I'll sidestep the question of when you need to write your own copy constructor and concentrate on the problem of how you write it. I'll use the CBox class to make the discussion more concrete.

The copy constructor is a constructor that creates a new object from an existing object of the same type. It therefore needs to accept an object of the class as an argument. You might consider writing the prototype like this:

```
CBox(CBox& initB);
```

Now, think about what happens when this constructor is called. Suppose you write this definition:

```
CBox myBox {cigar};
```

This generates a call of the copy constructor. This seems to be no problem, until you realize that the argument is passed by value. So, before cigar can be passed to the constructor, the compiler needs to arrange to make a copy of it. Naturally, it calls the copy constructor to make a copy of the argument to the copy constructor. Unfortunately, since it is passed by value, this call also needs a copy of its argument to be made, so the copy constructor is called again, and so on and so on. You end up with an infinite number of calls to the copy constructor.

The solution, as I'm sure you have guessed, is to use a const reference parameter. You can write the prototype of the copy constructor like this:

```
CBox(const CBox& initB);
```

Now, the argument to the copy constructor doesn't need to be copied. The argument is used to initialize the reference parameter so no copying takes place. As you remember from the discussion on references, if a parameter to a function is a reference, no copying of the argument occurs when the function is called. The function accesses the argument in the caller function directly. The const qualifier ensures that the argument can't be modified by the function.

> NOTE This is another important use of the const qualifier. You should always define a reference parameter of a function as const unless the function will modify it.

You could implement the copy constructor as follows:

```
CBox::CBox(const CBox& initB) :
 m_Length {initB.m_Length}, m_Width {initB.m_Width}, m_Height {initB.m_Height}
 {}
```

This definition assumes that it appears outside of the class definition. The constructor name is qualified with the class name using the scope resolution operator. Each data member of the object being created is initialized with the corresponding member of the object passed as the argument in the member initialization list.

The CBox class is not an example of when you need to write a copy constructor. As you have seen, the default copy constructor works perfectly well with CBox objects. I will get to why and when you need to write your own copy constructor in the next chapter.

## SUMMARY

You now understand the basic ideas of classes. You're going to see more and more about using classes throughout the rest of the book.

## EXERCISES

- 1. Define a struct Sample that contains two integer data items. Write a program that defines two objects of type Sample, called a and b. Set values for the data items that belong to a and then check that you can copy the values into b by simple assignment.

- 2. Add a char* member to the Sample struct in the previous exercise called sPtr. When you fill in the data for a, dynamically create a string buffer initialized with "Hello World!" and make a.sPtr point to it. Copy a into b. What happens when you change the contents of the character buffer pointed to by a.sPtr and then output the contents of the string pointed to by b.sPtr? Explain what is happening. How would you get around this?

- 3. Create a function that accepts a pointer to an object of type Sample as an argument and that outputs the values of the members of the object that is passed to it. Test this function by extending the program that you created for the previous exercise.

- 4. Define a class CRecord with two private data members that store a name up to 14 characters long and an integer item number. Define a getRecord() function member of the CRecord class that will set values for the data members by reading input from the keyboard, and a putRecord() function member that outputs the values of the data members. Implement the getRecord() function so that a calling program can detect when a zero item-number is entered. Test your CRecord class with a main() function that reads and outputs CRecord objects until a zero item-number is entered.

- 5. Define a class to represent a push-down stack of integers. A stack is a list of items that permits adding ("pushing") or removing ("popping") items only from one end and works on a last-in, first-out principle. For example, if the stack contained [10 4 16 20], pop() would return 10, and the stack would then contain [4 16 20]; a subsequent push(13) would leave the stack as [13 4 16 20]. You can't get at an item that is not at the top without first popping the ones above it. Your class should implement push() and pop() functions, plus a print() function so that you can check the stack contents. Store the list internally as an array, for now. Write a test program to verify the correct operation of your class.

- 6. What happens with your solution to the previous exercise if you try to pop more items than you've pushed, or save more items than you have space for? Can you think of a robust way to trap this? Sometimes you might want to look at the number at the top of the stack without removing it; implement a peek() function to do this.

