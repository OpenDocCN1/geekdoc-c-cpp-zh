
![](img/a735f9b626e35f219906b2e4385b73b7_421_0.png)

### Figure 1 The Interface of the CashRegister Class

A mutator member function changes the object on which it operates.

An accessor member function does not change the object on which it operates. Use accessors.

has two mutators: clear and add_item. After you call either of these functions, the total amount and item count are changed.

Accessors just query the object for some information without changing it. The CashRegister class has two accessors: get_total and get_count. Applying either of these functions to a CashRegister object simply returns a value and does not modify the object. In C++, you should use the const reserved word to mark accessor functions (see Programming Tip 9.2 on page 402), like this: double get_total() const;

Member functions are invoked using the dot notation that you have already seen with string and stream functions:

```cpp
CashRegister register1; // Defines a CashRegister object
register1.clear(); // Invokes a member function
```

Now we know what a CashRegister object can do, but not how it does it. Of course, to use CashRegister objects in our programs, we don't need to know. We simply use the public interface. Figure 1 shows the interface of the cash register class. The mutator functions are shown with arrows pointing inside the private data to indicate that they modify the data. The accessor functions are shown with arrows pointing the other way to indicate that they just read the data.

## SELF CHECK

5. What does the following code segment print?

```cpp
CashRegister reg;
reg.clear();
reg.add_item(0.95);
reg.add_item(0.95);
cout << reg.get_count() << " " << reg.get_total() << endl;
```

6. What is wrong with the following code segment?

```cpp
CashRegister reg;
reg.clear();
reg.add_item(0.95);
cout << reg.get_amount_due() << endl;
```

7. Declare a member function get_dollars of the CashRegister class that yields the dollar value of the total amount of the sale.

8. Name two accessor member functions of the string class.

9. Is the getter member function of the istream class an accessor or a mutator?

Practice It Now you can try these exercises at the end of the chapter: R9.3, R9.7.

## Common Error 9.1

### Forgetting a Semicolon

Braces { } are common in C++ code, and usually you do not place a semicolon after the closing brace. However, class definitions always end in };. A common error is to forget that semicolon:

```cpp
class CashRegister
{
public:
private:
...} // Forgot semicolon
```

```cpp
int main()
{
... // Many compilers report the error in this line
...
}
```

This error can be extremely confusing to many compilers. There is syntax, now obsolete but supported for compatibility with old code, to define class types and variables of that type simultaneously. Because the compiler doesn't know that you don't use that obsolete construction, it tries to analyze the code wrongly and ultimately reports an error. Unfortunately, it may report the error several lines away from the line in which you forgot the semicolon.

If the compiler reports bizarre errors in lines that you are sure are correct, check that each of the preceding class definitions is terminated by a semicolon.

## 9.3 Data Members

An object holds data members that are accessed by member functions.

An object stores its data in **data members**. These are variables that are declared inside the class.

When implementing a class, you have to determine which data each object needs to store. The object needs to have all the information necessary to carry out any member function call.

Go through all member functions and consider their data requirements. It is a good idea to start with the accessor functions. For example, a `CashRegister` object must be able to return the correct value for the `get_total` function. That means, it must either store all entered prices and compute the total in the function call, or it must store the total.

Now apply the same reasoning to the `get_count` function. If the cash register stores all entered prices, it can count them in the `get_count` function. Otherwise, you need to have a variable for the count.

![](img/a735f9b626e35f219906b2e4385b73b7_422_0.png)

Like a wilderness explorer who needs to carry all items that may be needed, an object needs to store the data required for any function calls.

The add_item function receives a price as an argument, and it must record the price. If the CashRegister object stores an array of entered prices, then the add_item function appends the price. On the other hand, if we decide to store just the item total and count, then the add_item function updates these two variables.

Finally, the clear function must prepare the cash register for the next sale, either by emptying the array of prices or by setting the total and count to zero.

> Every object has its own set of data members.

We have now discovered two different ways of representing the data that the object needs. Either of them will work, and we have to make a choice. We will choose the simpler one: variables for the total price and the item count. (Other options are explored in Exercises P9.3 and P9.4.)

The data members are defined in the private section of the class definition:

```cpp
class CashRegister
{
public:
    // See Section 9.2
private:
    int item_count;
    double total_price;
};
```

Every CashRegister object has a separate copy of these data members (see Figure 2).

Because the data members are defined to be private, only the member functions of the class can access them. Programmers using the CashRegister class cannot access the data members directly:

```cpp
int main()
{
    ...
    cout << register1.item_count; // Error--use get_count() instead
    ...
}
```

> Private data members can only be accessed by member functions of the same class.

All data access must occur through the public interface. Thus, the data members of an object are effectively hidden from the programmer using the class. While it is theoretically possible in C++ to leave data members unencapsulated (by placing them into the public section), this is very uncommon in practice. We will always make all data members private in this book.

![](img/a735f9b626e35f219906b2e4385b73b7_423_0.png)

### Figure 2 Data Members of CashRegister Objects

![](img/a735f9b626e35f219906b2e4385b73b7_424_0.png)

These cash registers have common behavior, but each of them has a different state. Similarly, objects of a class can have their data members set to different values.

- 10. What is the value of register1.item_count, register1.total_price, register2.item_count, and register2.total_price after these statements?

    ```cpp
    CashRegister register1;
    register1.clear();
    register1.add_item(0.90);
    register1.add_item(0.95);
    CashRegister register2;
    register2.clear();
    register2.add_item(1.90);
    ```

- 11. What is wrong with this code segment?

    ```cpp
    CashRegister register2;
    register2.clear();
    register2.add_item(0.95);
    cout << register2.total_price << endl;
    ```

- 12. Consider a class Time that represents a point in time, such as 9 A.M. or 3:30 P.M. Give two different sets of data members that can be used for implementing the Time class.

- 13. Suppose the implementor of the Time class changes from one implementation strategy to another, keeping the public interface unchanged. What do the programmers who use the Time class need to do?

- 14. Consider a class grade that represents a letter grade, such as A+ or B. Give two different sets of data members that can be used for implementing the Grade class.

Practice It Now you can try these exercises at the end of the chapter: R9.16, R9.17, R9.18.

## 9.4 Member Functions

The definition of a class declares its member functions. Each member function is defined separately, after the class definition. The following sections show how to define member functions.

### 9.4.1 Implementing Member Functions

Here is the implementation of the add_item function of the CashRegister class.

```cpp
void CashRegister::add_item(double price)
{
 item_count++;
 total_price = total_price + price;
}
```

The CashRegister:: prefix makes it clear that we are defining the add_item function of the CashRegister class. In C++ it is perfectly legal to have add_item functions in other classes as well, and it is important to specify exactly which add_item function we are defining. (See Syntax 9.2 on page 400.) You use the ClassName::add_item syntax only when defining the function, not when calling it. When you call the add_item member function, the call has the form object.add_item(...).

> Use the ClassName:: prefix when defining member functions.

When defining an accessor member function, supply the reserved word const following the closing parenthesis of the parameter list. Here is the get_count member function:

```cpp
int CashRegister::get_count() const
{
 return item_count;
}
```

You will find the other member functions with the example program at the end of this section.

### 9.4.2 Implicit and Explicit Parameters

Whenever you refer to a data member, such as item_count or total_price, in a member function, it denotes the data member of the object on which the member function was invoked.

For example, consider the call

```cpp
register1.add_item(1.95);
```

The first statement in the CashRegister::add_item function is

```cpp
item_count++;
```

Which item_count is incremented? In this call, it is the item_count of the register1 object. (See Figure 3.)

![](img/a735f9b626e35f219906b2e4385b73b7_425_0.png)

When an item is added, it affects the data members of the cash register object on which the function is invoked.
