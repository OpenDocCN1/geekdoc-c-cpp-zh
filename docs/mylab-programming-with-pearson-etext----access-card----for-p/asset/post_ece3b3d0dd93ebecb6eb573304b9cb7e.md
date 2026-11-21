
- 2. Self-Test Exercise 17 asked you to overload the operator >> and the operator << for a class Pairs. Complete and test this exercise. Implement the default constructor and the constructors with one and two int parameters. The one-parameter constructor should initialize the first member of the pair; the second member of the pair is to be 0.

- Overload binary operator+ to add pairs according to the rule
  (a, b) + (c, d) = (a + c, b + d)

- Overload operator- analogously.

- Overload operator* on Pairs and int according to the rule
  (a, b) * c = (a * c, b * c)

- Write a program to test all the member functions and overloaded operators in your class definition.

- 3. Self-Test Exercise 18 asked you to overload the operator >> and the operator << for a class Percent. Complete and test this exercise. Implement the default constructor and the constructor with one int parameter. Overload the + and - operators to add and subtract percents. Also, overload the * operator to allow multiplication of a percent by an integer.

- Write a program to test all the member functions and overloaded operators in your class definition.

## PROGRAMMING PROJECTS

Programming Projects require more problem-solving than Practice Programs and can usually be solved many different ways. Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- 1. In Chapter 8 we discussed vectors, which are like arrays that can grow in size. Suppose that vectors were not defined in C++. Define a class called VectorDouble that is like a class for a vector with base type double. Your class VectorDouble will have a private member variable for a dynamic array of doubles. It will also have two member variables of type int: one called max_count for the size of the dynamic array of doubles; and one called count for the number of array positions currently holding values. (max_count is the same as the capacity of a vector; count is the same as the size of a vector.)

  If you attempt to add an element (a value of type double) to the vector object of the class VectorDouble and there is no more room, then a new dynamic array with twice the capacity of the old dynamic array is created and the values of the old dynamic array are copied to the new dynamic array.

  Your class should have all of the following:

  - Three constructors: a default constructor that creates a dynamic array for 50 elements, a constructor with one `int` argument for the number of elements in the initial dynamic array, and a copy constructor.
  - A destructor.
  - A suitable overloading of the assignment operator `=`.
  - A suitable overloading of the equality operator `==`. To be equal, the values of `count` and the count array elements must be equal, but the values of `max_count` need not be equal.
  - Member functions `push_back`, `capacity`, `size`, `reserve`, and `resize` that behave the same as the member functions of the same names for vectors.
  - Two member functions to give your class the same utility as the square brackets: `value_at(i)`, which returns the value of the `i`th element in the dynamic array; and `change_value_at(d, i)`, which changes the `double` value at the `i`th element of the dynamic array to `d`. Enforce the suitable restrictions on the arguments to `value_at` and `change_value_at`. (Your class will not work with the square brackets. It can be made to work with square brackets, but we have not covered the material which tells you how to do that.)

- 2. Define a class rational numbers. A rational number is a number that can be represented as the quotient of two integers. For example, 1/2, 3/4, 64/2, and so forth are all rational numbers. (By 1/2, etc., we mean the everyday meaning of the fraction, not the integer division this expression would produce in a C++ program.) Represent rational numbers as two values of type `int`, one for the numerator and one for the denominator. Call the class Rational1.

  Include a constructor with two arguments that can be used to set the member variables of an object to any legitimate values. Also include a constructor that has only a single parameter of type `int`; call this single parameter `whole_number` and define the constructor so that the object will be initialized to the rational number `whole_number/1`. Also include a default constructor that initializes an object to 0 (that is, to 0/1).

  Overload the input and output operators `>>` and `<<`. Numbers are to be input and output in the form 1/2, 15/32, 300/401, and so forth. Note that the numerator, the denominator, or both may contain a minus sign, so -1/2, 15/-32, and -300/-401 are also possible inputs. Overload all of the following operators so that they correctly apply to the type Rational1: `==`, `<`, `<=`, `>`, `>=`, `+`, `-`, `*`, and `/`. Also write a test program to test your class.

  (Hints: Two rational numbers a/b and c/d are equal if a*d equals c*b. If b and d are positive rational numbers, a/b is less than c/d provided a*d is less than c*b. You should include a function to normalize the values stored so that, after normalization, the denominator is positive and the numerator and denominator are as small as possible. For example, after normalization 4/-8 would be represented the same as -1/2. You should also write a test program to test your class.)

- 3. Define a class for complex numbers. A complex number is a number of the form

  a + b * i

  where, for our purposes, a and b are numbers of type double, and i is a number that represents the quantity √-1. Represent a complex number as two values of type double. Name the member variables real and imaginary. (The variable for the number that is multiplied by i is the one called imaginary.) Call the class Complex.

  Include a constructor with two parameters of type double that can be used to set the member variables of an object to any values. Also include a constructor that has only a single parameter of type double; call this parameter real_part and define the constructor so that the object will be initialized to real_part+0*i. Also include a default constructor that initializes an object to 0 (that is, to 0+0*i). Overload all of the following operators so that they correctly apply to the type Complex: ==, +, -, *, >>, and <<. You should write a test program to test your class.

  (Hints: To add or subtract two complex numbers, you add or subtract the two member variables of type double. The product of two complex numbers is given by the following formula:

  (a + b*i)*(c + d*i) == (a*c - b*d) + (a*d + b*c)*i

  In the interface file, you should define a constant i as follows:

  ```
  const Complex i(0, 1);
  ```

  This defined constant i will be the same as the i discussed earlier.)

- 4. Enhance the definition of the class StringVar given in Displays 11.11 and 11.12 by adding all of the following:

  - Member function copy_piece, which returns a specified substring; member function one_char, which returns a specified single character; and member function set_char, which changes a specified character
  - An overloaded version of the == operator (note that only the string values have to be equal; the values of max_length need not be the same)
  - An overloaded version of + that performs concatenation of strings of type StringVar
  - An overloaded version of the extraction operator >> that reads one word (as opposed to input_line, which reads a whole line)

  If you did the section on overloading the assignment operator, then add it as well. Also write a suitable test program and thoroughly test your class definition.

- 5. Define a class called Text whose objects store lists of words. The class Text will be just like the class StringVar except that the class Text will use a dynamic array with base type StringVar rather than base type char and will mark the end of the array with a StringVar object consisting of a single blank, rather than using '\0' as the end marker. Intuitively, an object of the class Text represents text consisting of words separated by blanks. Enforce the restriction that the array elements of type StringVar contain no blanks (except for the end marker elements of type StringVar).

  Your class Text will have member functions corresponding to all the member functions of StringVar. The constructor with an argument of type const char a[] will initialize the Text object in the same way as described below for input_line. If the C-string argument contains the new-line symbol '\n', that is considered an error and ends the program with an error message.

  The member function input_line will read blank separated strings and store each string in one element of the dynamic array with base type StringVar. Multiple blank spaces are treated the same as a single blank space. When outputting an object of the class Text, insert one blank between each value of type StringVar. You may either assume that no tab symbols are used or you can treat the tab symbols the same as a blank; if this is a class assignment, ask your instructor how you should treat the tab symbol.

  Add the enhancements described in Programming Project 6. The overloaded version of the extraction operator >> will fill only one element of the dynamic array.

- 6. Using dynamic arrays, implement a polynomial class with polynomial addition, subtraction, and multiplication.

  Discussion: A variable in a polynomial does very little other than act as a placeholder for the coefficients. Hence, the only interesting thing
