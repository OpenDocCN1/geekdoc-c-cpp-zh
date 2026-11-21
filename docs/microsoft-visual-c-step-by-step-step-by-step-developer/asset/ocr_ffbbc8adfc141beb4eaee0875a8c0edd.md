# Declaring array variables

You declare an array variable by specifying the name of the element type, followed by a pair of square brackets, followed by the variable name. The square brackets signify that the variable is an array. For example, to declare an array of int variables named pins (for holding a set of personal identification numbers), you can write the following:

```
int[] pins; // Personal Identification Numbers
```

> Note If you're a Microsoft Visual Basic programmer, notice that the declaration uses square brackets, not parentheses. If you're familiar with C and C++, also notice that the size of the array is not part of the declaration. Additionally, the square brackets must be placed before the variable name.

You are not restricted to using primitive types as array elements. You can also create arrays of structures, enumerations, and classes. For example, you can create an array of Date structures like this:

```
Date[] dates;
```

> Tip It's often useful to give array variables plural names, such as places (where each element is a Place), people (where each element is a Person), or times (where each element is a Time).

# Creating an array instance

Arrays are reference types, regardless of the type of their elements. This means that an array variable refers to a contiguous block of memory holding the array elements on the heap, just as a class variable refers to an object on the heap. (For a description of values and references, and the differences between the stack and the heap, see Chapter 8, “Understanding values and references.”) This rule applies regardless of the type of the data items in the array. Even if the array contains a value type such as int, the memory will still be allocated on the heap; this is the one case where value types are not allocated on the stack.

Remember that when you declare a class variable, memory is not allocated for the object until you create the instance by using the new keyword. Arrays follow the same pattern: When you declare an array variable, you don't declare its size, and no memory is allocated (other than to hold the reference on the stack). The array is given memory only when the instance is created; this is also the point at which you specify the size of the array.

To create an array instance, you use the new keyword followed by the element type, followed by the size of the array you're creating enclosed between square brackets. Creating an array also initializes its elements by using the new-familiar default values (0, null, or false, depending on whether the type is numeric, a reference, or a Boolean, respectively). For example, to create and initialize a new array of four integers for the pins variable declared earlier, you write this:

```
pins = new int[4];
```