
### SYNTAX

```cpp
try
{
    Some_Statements
    // Either some code with a throw statement or a
    // function invocation that might throw an
    // exception
    Some_More_Statements
}
catch(Type_Name e)
{
    // Code to be performed if a value of the
    // catch-block parameter type is thrown in the
    // try block
}
```

### EXAMPLE

See Display 16.2.

## SELF-TEST EXERCISES

- 1. What output is produced by the following code?

  ```cpp
  int wait_time = 46;
  try
  {
      cout << "Try block entered.\n";
      if (wait_time > 30)
          throw wait_time;
      cout << "Leaving try block.\n";
  }
  catch(int thrown_value)
  {
      cout << "Exception thrown with\n"
           << "wait_time equal to " << thrown_value << endl;
  }
  cout << "After catch block." << endl;
  ```

- 2. What would be the output produced by the code in Self-Test Exercise 1 if we make the following change? Change the line

  `int wait_time = 46;`

  to

  `int wait_time = 12;`

- 3. In the code given in Self-Test Exercise 1, what is the throw statement?

- 4. What happens when a throw statement is executed? This is a general question. Tell what happens in general, not simply what happens in the code in Self-Test Question 1 or some other sample code.

- 5. In the code given in Self-Test Exercise 1, what is the try block?

- 6. In the code given in Self-Test Exercise 1, what is the catch block?

- 7. In the code given in Self-Test Exercise 1, what is the catch-block parameter?

## Defining Your Own Exception Classes

A throw statement can throw a value of any type. A common thing to do is to define a class whose objects can carry the precise kind of information you want thrown to the catch block. An even more important reason for defining a specialized exception class is so that you can have a different type to identify each possible kind of exceptional situation.

An exception class is just a class. What makes an exception class is how it's used. Still, it pays to take some care in choosing an exception class's name and other details. Display 16.3 contains an example of a program with a programmer-defined exception class. This is just a toy program to illustrate some C++ details about exception handling. It uses much too much machinery for such a simple task, but it is an otherwise uncluttered example of some C++ details.

Notice the throw statement, reproduced in what follows:

```
throw NoMilk(donuts);
```

The part NoMilk(donuts) is an invocation of a constructor for the class NoMilk. The constructor takes one int argument (in this case donuts) and creates an object of the class NoMilk. That object is then “thrown.”

## Multiple Throws and Catches

A try block can potentially throw any number of exception values, and they can be of differing types. In any one execution of the try block, only one exception will be thrown (since a thrown exception ends the execution of the try block), but different types of exception values can be thrown on different occasions when the try block is executed. Each catch block can catch only catch values of one type, but you can catch exception values of differing types by placing more than one catch block after a try block. For example, the program in Display 16.4 has two catch blocks after its try block.

Note that there is no parameter in the catch block for DivideByZero. If you do not need a parameter, you can simply list the type with no parameter.

## DISPLAY 16.3 Defining Your Own Exception Class

```cpp
#include <iostream>
using namespace std;
class NoMilk
{
public:
    NoMilk();
    NoMilk(int how_many);
    int get_donuts();
private:
    int count;
};
int main()
{
    int donuts, milk;
    double dpg;
    try
    {
        cout << "Enter number of donuts:\n";
        cin >> donuts;
        cout << "Enter number of glasses of milk:\n";
        cin >> milk;
        if (milk < 0)
            throw NoMilk(donuts);
        dpg = static_cast<double>(milk);
        cout << donuts << " donuts.\n"
             << "milk = " << milk << " glasses of milk.\n"
             << "You have " << dpg
             << " donuts for each glass of milk.\n";
    }
    catch(NoMilk e)
    {
        cout << e.get_donuts() << " donuts, and No Milk!\n"
             << "Go buy some milk.\n";
    }
    cout << "<End of program.";
    return 0;
}
NoMilk::NoMilk()
{}
NoMilk::NoMilk(int how_many) : count(how_many)
{}
int NoMilk::get_donuts()
{
    return count;
}
```

This is just a toy example to learn C++ syntax. Do not take it as an example of good typical use of exception handling.

The sample dialogues are the same as in Display 16.2.

## DISPLAY 16.4 Catching Multiple Exceptions (part 1 of 2)

Although not done here, exception classes can have their own interface and implementation files and can be put in a namespace. This is another toy example.

```cpp
#include <iostream>
#include <string>
using namespace std;
class NegativeNumber
{
public:
NegativeNumber();
NegativeNumber(string take_me_to_your_catch_block);
string get_message();
private:
string message;
};
class DivideByZero
{
};
int main()
{
int jem_hadar, klingons;
double portion;
try
{
cout << "Enter number of JemHadar warriors:\n";
cin >> jem_hadar;
if (jem_hadar < 0)
throw NegativeNumber("JemHadar");
cout << "How many Klingon warriors do you have?\n";
cin >> klingons;
if (klingons < 0)
throw NegativeNumber("Klingons");
if (klingons == 0)
portion = jem_hadar/static_cast<double>(klingons);
else
throw DivideByZero();
cout << "Each Klingon must fight "
<< portion << " JemHadar.\n";
}
catch(NegativeNumber e)
{
cout << "Cannot have a negative number of "
<< e.get_message() << endl;
}
catch (DivideByZero)
{
    cout << "Send for help.\n";
}

cout << "End of program.\n";
return 0;
}

NegativeNumber::NegativeNumber()
{}

NegativeNumber::NegativeNumber(string take_me_to_your_catch_block)
    : message(take_me_to_your_catch_block)
{}

string NegativeNumber::get_message()
{
    return message;
}
```

## Sample Dialogue 1

```
Enter number of JemHadar warriors:
1000
How many Klingon warriors do you have?
500
Each Klingon must fight 2.0 JemHadar.
End of program
```

## Sample Dialogue 2

```
Enter number of JemHadar warriors:
-10
Cannot have a negative number of JemHadar
End of program.
```

## Sample Dialogue 3

```
Enter number of JemHadar warriors:
1000
How many Klingon warriors do you have?
0
Send for help.
End of program.
```

## PITFALL Catch the More Specific Exception First

When catching multiple exceptions, the order of the catch blocks can be important. When an exception value is thrown in a try block, the following catch blocks are tried in order, and the first one that matches the type of the exception thrown is the one that is executed.

For example, the following is a special kind of catch block that will catch a thrown value of any type:

```
catch(...)
{
    <Place whatever you want in here>
}
```

The three dots do not stand for something omitted. You actually type in those three dots in your program. This makes a good default catch block to place after all other catch blocks. For example, we could add it to the catch blocks in Display 16.4 as follows:

```
catch(NegativeNumber e)
{
    cout << "Cannot have a negative number of "
         << e.get_message() << endl;
}
catch(DivideByZero)
{
    cout << "Send for help.\n";
}
catch(...)
{
    cout << "Unexplained exception.\n";
}
```

However, it only makes sense to place this default catch block at the end of a list of catch blocks. For example, suppose we instead used:

```
catch(NegativeNumber e)
{
    cout << "Cannot have a negative number of "
         << e.get_message() << endl;
}
catch(...)
{
    cout << "Unexplained exception.\n";
}
catch(DivideByZero)
{
    cout << "Send for help.\n";
}
```

With this second ordering, an exception (a thrown value) of type NegativeNumber will be caught by the NegativeNumber catch block, as it should be. However, if a value of type DivideByZero were thrown, it would be caught by the block that starts catch(...). So, the DivideByZero catch block could never be reached. Fortunately, most compilers tell you if you make this sort of mistake.

## PROGRAMMING TIP Exception Classes Can Be Trivial

Here we reproduce the definition of the exception class DivideByZero from Display 16.4:

```
class DivideByZero
{};
```

This exception class has no member variables and no member functions (other than the default constructor). It has nothing but its name, but that is useful enough. Throwing an object of the class DivideByZero can activate the appropriate catch block, as it does in Display 16.4.

When using a trivial exception class, you normally do not have anything you can do with the exception (the thrown value) once it gets to the catch block. The exception is just being used to get you to the catch block. Thus, you can omit the catch-block parameter. (You can omit the catch-block parameter anytime you do not need it, whether the exception type is trivial or not.)

## Throwing an Exception in a Function

Sometimes it makes sense to delay handling an exception. For example, you might have a function with code that throws an exception if there is an attempt to divide by zero, but you may not want to catch the exception in that function. Perhaps some programs that use that function should simply end if the exception is thrown, and other programs that use the function should do something else. So you would not know what to do with the exception if you caught it inside the function. In these cases, it makes sense to not catch the exception in the function definition, but instead to have any program (or other code) that uses the function place the function invocation in a try block and catch the exception in a catch block that follows that try block.

Look at the program in Display 16.5. It has a try block, but there is no throw statement visible in the try block. The statement that does the throwing in that program is

```
if (bottom == 0)
    throw DivideByZero();
```
