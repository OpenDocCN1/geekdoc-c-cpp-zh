
Private access is a level of method accessibility that limits method access to the containing class.

A static method can be called without referring to an object.

A nonstatic method requires an object reference.

A return type indicates what kind of value a method will return to any other method that calls it.

A method's type is its return type.

A variable's scope is the area where it is known and can be used.

Implementation hiding means keeping the details of a method's operations hidden.

To interface with a system is to interact with it.

A black box is any device you can use without knowing how it works internally.

A client of a method is a method that uses it.

A multifile assembly is a group of files containing methods that work together to create an application.

A local variable is one that is declared in the current method.

A formal parameter is a parameter within a method header that accepts a value.

Actual parameters are arguments within a method call.

A return statement causes a value to be sent back from a method to its calling method.

Nested method calls are method calls placed inside other method calls.

When data is passed by reference to a method, the method receives the memory address of the argument passed to it.

When you use a value parameter in a method header, you indicate the parameter's type and name, and the method receives a copy of the value passed to it.

When you use a reference parameter to a method, the parameter must have been assigned a value before you use it in the method call, and the method receives the parameter's address.

When you use an output parameter, it need not contain an original value, and the method receives the parameter's address.

Aliases are alternate names or pseudonyms.

A parameter array is a local array declared within a method header.

The keyword params is used to declare a local array in a method so the method can receive any number of arguments.

Overloading involves using one term to indicate diverse meanings. When you overload a C# method, you write multiple methods with the same name but different parameter lists.

A method's signature is composed of its name and parameter list.

Ambiguous methods are overloaded methods for which the compiler cannot determine which one to use.

## REVIEW QUESTIONS

- 1. At most, a class can contain ______ method(s).
| a. 0 | c. 2 |
| b. 1 | d. any number of |

- 2. What is the most important reason for creating methods within a program?
| a. Methods are easily reusable. | b. Because all methods must be stored in the same class, they are easy to find. |
| c. The Main() method becomes more detailed. | d. All of these are true. |

- 3. In C#, a method must include all of the following except a ______ .
| a. method declaration | c. body |
| b. parameter list | d. closing curly brace |

- 4. A method declaration must contain ______ .
| a. a statement of purpose | c. the static modifier |
| b. declared accessibility | d. a return type |

- 5. If you use the keyword modifier static in a method header, you indicate that the method ______ .
| a. can be called without referring to an object | b. cannot be copied |
| c. cannot be overloaded | d. can be ambiguous |

- 6. When you write the method declaration for a method that can receive a parameter, you need to include all of the following items except ______ .
| a. a pair of parentheses | c. a local name for the parameter |
| b. the type of the parameter | d. an initial value for the parameter |

- 7. Suppose you have declared a variable as int myAge = 21;. Which of the following is a legal call to a method with the declaration public static void AMethod(int num)?
| a. AMethod(int 55); | c. AMethod(int myAge); |
| b. AMethod(myAge); | d. AMethod(); |

- 8. Suppose you have declared a method named `public static void CalculatePay(double rate)`. Which is true of a method that calls the `CalculatePay()` method?
| a. The calling method must contain a declared `double` named `rate`. | b. The calling method might contain a declared `double` named `rate`. |
| c. The calling method cannot contain a declared `double` named `rate`. | d. The calling method can contain no declared `double` variables. |

- 9. In the method call `PrintTheData(double salary);`, `salary` is the ________ parameter.
| a. formal | c. proposed |
| b. actual | d. preferred |

- 10. A program contains the method call `PrintTheData(salary);`. In the method definition, the name of the formal parameter must be ________.
  - a. `salary`
  - b. any legal identifier other than `salary`
  - c. any legal identifier
  - d. omitted

- 11. What is a correct declaration for a method that receives two `double` arguments and calculates the difference between them?
| a. `public static void CalcDifference(double price1, price2);` | b. `public static void CalcDifference(double price1, double price2)` |
| c. `public static void CalcDifference(double price1, double anotherPrice)` | d. Two of these are correct. |

- 12. A method is declared as `double CalcPay(int hoursWorked)`. Suppose you write a `Main()` method containing `int hours = 35;` and `double pay;`. Which of the following represents a correct way to call the `CalcPay()` method from the `Main()` method?
| a. `hours = CalcPay();` | c. `pay = CalcPay(hoursWorked);` |
| b. `hours = CalcPay(pay);` | d. `pay = CalcPay(hours);` |

- 13. Which is *not* a type of method parameter in C#?
| a. value | c. forensic |
| b. reference | d. output |

- 14. Which type of method parameter receives the address of the variable passed in?
| a. a value parameter | c. an output parameter |
| b. a reference parameter | d. two of the above |

- 15. Assume you declare a variable as int x = 100; and correctly pass it to a method with the declaration public static void IncreaseValue(ref int x). There is a single statement within the IncreaseValue() method: x = x + 25;. Back in the Main() method, after the method call, what is the value of x?
| a. 100 | c. It is impossible to tell. |
| b. 125 | d. The program will not run. |

- 16. Assume you declare a variable as int x = 100; and correctly pass it to a method with the declaration public static void IncreaseValue(int x). There is a single statement within the IncreaseValue() method: x = x + 25;. Back in the Main() method, after the method call, what is the value of x?
| a. 100 | c. It is impossible to tell. |
| b. 125 | d. The program will not run. |

- 17. What is the difference between a reference parameter and an output parameter?
| a. A reference parameter receives a memory address; an output parameter does not. | b. A reference parameter occupies a unique memory address; an output parameter does not. |
| c. A reference parameter must have an initial value; an output parameter need not. | d. A reference parameter need not have an initial value; an output parameter must. |

- 18. Methods are ambiguous when they ______.
| a. are overloaded | c. are indistinguishable to the compiler |
| b. are written in a confusing manner | d. have the same parameter type as their return type |

- 19. Which of the following pairs of method declarations represent correctly overloaded methods?
  - a. public static void MethodA(int a)
     public static void MethodA(int b, double c)
  - b. public static void MethodB(double d)
     public static void MethodB()
  - c. public static double MethodC(int e)
     public static double MethodD(int f)
  - d. Two of these are correctly overloaded methods.

- 20. Which of the following pairs of method declarations represent correctly overloaded methods?
  - a. public static void Method(int a)
     public static void Method(int b)
  - b. public static void Method(double d)
     public static int Method ()
  - c. public static double Method(int e)
     public static int Method(int f)
  - d. Two of these are correctly overloaded methods.

## EXERCISES

- 1. a. Create a class named Numbers whose Main() method holds two integer variables. Assign values to the variables. Within the class, create two methods, Sum() and Difference(), that compute the sum of and difference between the values of the two variables, respectively. Each method should perform the computation and display the results. In turn, call each of the two methods from Main(), passing the values of the two integer variables. Save the program as Numbers.cs.
   b. Add a method named Product() to the Numbers class. This method should compute the multiplication product of two integers, but not display the answer. Instead, it should return the answer to the calling Main() method, which displays the answer. Save the program as Numbers2.cs.

- 2. a. Create a class named InchesToFeet. Its Main() method holds an integer variable named inches to which you will assign a value. Create a method to which you pass inches. The method displays inches in feet and inches. For example, 67 inches is 5 feet 7 inches. Save the program as InchesToFeet.cs.
   b. Add a second method to the InchesToFeet class. This method displays a passed argument as yards, feet, and inches. For example, 67 inches is 1 yard, 2 feet, and 7 inches. Add a statement to the Main() method so that after it calls the method to convert inches to feet and inches, it passes the same variable to the new method to convert the same value to yards, feet, and inches. Save the program as InchesToYards.cs.

- 3. Create a class named Monogram. Its Main() method holds six character variables that hold your first, middle, and last initials, and a friend's first, middle, and last initials, respectively. Create a method named DisplayMonogram() to which you pass three initials. The method displays the initials surrounded by two asterisks on each side and with periods following each initial, as shown in the following example:
   ** J. M. F. **
   Within the Main() method, call the DisplayMonogram() method twice—once using your initials and once using your friend's initials. Save the program as Monogram.cs.
