
In the `int f() const;` declaration, the `const` keyword is a promise to the compiler that code written by the author to implement function `f` will not change anything in the calling object.

In the `int g(const A& x);` declaration, the `const` keyword is a promise to the compiler that code written by the class author will not change the argument plugged in for `x`.

- 12. The difference between a (binary) operator (such as `+`, `*`, `/`, and so forth) and a function involves the syntax of how they are called. In a function call, the arguments are given in parentheses after the function name. With an operator, the arguments are given before and after the operator. Also, you must use the reserved word `operator` in the declaration and in the definition of an overloaded operator.

The modified definition of the class `Money` is shown here. The part in color is new. We have omitted some comments to save space, but all the comments shown in Display 11.5 should be included in this definition.

```
class Money
{
public:
    friend Money operator +(const Money& amount1,
                            const Money& amount2);
    friend bool operator ==(const Money& amount1,
                            const Money& amount2);
    friend bool operator <(const Money& amount1,
                           const Money& amount2);
    //Precondition: amount1 and amount2 have been given
    //values.
    //Returns: true if amount1 is less than amount2;
    //otherwise, returns false.
    Money(long dollars, int cents);
    Money(long dollars);
    Money();
    double get_value() const;
    void input(istream& ins);
    void output(ostream& outs) const;
private:
    long all_cents;
};
```

You also must add the following definition of the overloaded operator `<`:

```
bool operator <(const Money& amount1,
                const Money& amount2)
{
    return (amount1.all_cents < amount2.all_cents);
}
```

- 14. The modified definition of the class Money is shown here. The part in color is new. We have omitted some comments to save space, but all the comments shown in Display 11.5 should be included in this definition. We have included the changes from the previous exercises in this answer, since it is natural to use the overloaded < operator in the definition of the overloaded <= operator.

```
class Money
{
public:
    friend Money operator +(const Money& amount1,
                           const Money& amount2);
    friend bool operator ==(const Money& amount1,
                            const Money& amount2);
    friend bool operator <(const Money& amount1,
                           const Money& amount2);
    //Precondition: amount1 and amount2 have been given
    //values.
    //Returns true if amount1 is less than amount2;
    //otherwise, returns false.
    friend bool operator <=(const Money& amount1,
                           const Money& amount2);
    //Precondition: amount1 and amount2 have been given
    //values.
    //Returns true if amount1 is less than or equal to
    //amount2; otherwise, returns false.
    Money(long dollars, int cents);
    Money();
    double get_value() const;
    void input(istream& ins);
    void output(ostream& outs) const;
private:
    long all_cents;
};
```

You also must add the following definition of the overloaded operator <= (as well as the definition of the overloaded operator < given in the previous exercise):

```
bool operator <=(const Money& amount1,
                 const Money& amount2)
{
    return ((amount1.all_cents < amount2.all_cents)
            || (amount1.all_cents == amount2.all_cents));
}
```

- 15. When overloading an operator, at least one of the arguments to the operator must be of a class type. This prevents changing the behavior of + for integers. Actually, this requirement prevents changing the effect of any operator on any built-in type.

- 16.
  ```
  //Uses cmath (for floor):
  Money::Money(double amount)
  {
      all_cents = floor(amount * 100);
  }
  ```

This definition simply discards any amount that is less than one cent. For example, it converts 12.34999 to the integer 1234, which represents the amount $12.34. It is possible to define the constructor to instead do other things with any fraction of a cent.

- 17.
  ```
  istream& operator >>(istream& ins, Pair& second)
  {
      char ch;
      ins >> ch; //discard initial '('
      ins >> second.f; //discard comma ','
      ins >> second.s; //discard final ')'
      return ins;
  }
  ostream& operator <<(ostream& outs, const Pair& second)
  {
      outs << '(';
      outs << second.f;
      outs << ', '; //You might prefer ","
      //to get an extra space
      outs << second.s;
      outs << ')';
      return outs;
  }
  ```

- 18.
  ```
  //Uses iostream:
  istream& operator >>(istream& ins, Percent& the_object)
  {
      char percent_sign;
      ins >> the_object.value;
      ins >> percent_sign;//Discards the % sign.
      return ins;
  }
  //Uses iostream:
  ostream& operator <<(ostream& outs,
      const Percent& a_percent)
  {
      outs << a_percent.value << '%';
      return outs;
  }
  ```

- 19.
  ```
  struct Score
  {
      int home_team;
      int opponent;
  };
  Score game[10];
  ```

- 20.
  ```
  //Reads in 5 amounts of money, doubles each amount,
  // and outputs the results.
  #include <iostream>

  <The definitions for the Money class go here>

  int main()
  {
      using namespace std;
      Money amount[5];
      int i;
      cout << "Enter 5 amounts of money:\n";
      for (i = 0; i < 5; i++)
          cin >> amount[i];
      for (i = 0; i < 5; i++)
          amount[i] = amount[i] + amount[i];
      cout << "After doubling, the amounts are:\n";
      for (i = 0; i < 5; i++)
      {
          cout << amount[i] << " ";
          cout << endl;
      }
      return 0;
  }
  ```

(You cannot use 2 * amount[i], since * has not been overloaded for operands of type Money.)

- 21. See answer 22.

- 22. This answer combines the answers to this and the previous Self-Test Exercise. The class definition would change to the following. (We have deleted some comments from Display 11.10 to save space, but you should include them in your answer.)

```
class TemperatureList
{
public:
    TemperatureList();
    int get_size() const;
    //Returns the number of temperatures on the list.
    void add_temperature(double temperature);
    double get_temperature(int position) const;

    //Precondition: 0 <= position < get_size() .
    //Returns the temperature that was added in position
    //specified. The first temperature that was added is
    //in position 0.
    bool full() const;
    friend ostream& operator <<(ostream& outs,
                                const TemperatureList& the_object);
private:
    double list[MAX_LIST_SIZE];//of temperatures in
    //Fahrenheit
    int size; //number of array positions filled
};
```

You also need to add the following member function definitions:

```
int TemperatureList::get_size() const
{
    return size;
}
```

```
//Uses iostream and cstdlib:
double TemperatureList::get_temperature(int position) const
{
    if ((position >= size) || (position < 0))
    {
        cout << "Error:"
             << " reading an empty list position.\n";
        exit(1);
    }
    else
        return (list[position]);
}
```

- 23. The constructor is named MyClass, the same name as the name of the class. The destructor is named ~MyClass.

- 24. The dialogue would change to the following:

> What is your name?
> Kathryn Janeway
> We are Borg
> We will meet again Kathryn Janeway
> Good-bye cruel world! The short life of
> this dynamic array is about to end.
> Good-bye cruel world! The short life of
> this dynamic array is about to end.
> End of demonstration

- 25. The StringVar before the :: is the name of the class. The StringVar right after the :: is the name of the member function. (Remember, a constructor is a member function that has the same name as the class.) The StringVar inside the parentheses is the type for the parameter string_object.

- 26. a. A destructor is a member function of a class. A destructor's name always begins with a tilde, ~, followed by the class name.
  - b. A destructor is called when a class object goes out of scope.
  - c. A destructor actually does whatever the class author programs it to do!
  - d. A destructor is supposed to delete dynamic variables that have been allocated by constructors for the class. Destructors may also do other cleanup tasks.

- 27. In the case of the assignment operator = and the copy constructor, if there are only built-in types for data, the default copy mechanism is exactly what you want, so the default works fine. In the case of the destructor, no dynamic memory allocation is done (no pointers), so the default do-nothing action is again what you want.

## PRACTICE PROGRAMS

Practice Programs can generally be solved with a short program that directly applies the programming principles presented in this chapter.

- 1. Modify the definition of the class Money shown in Display 11.8 so that all of the following are added:

  - a. The operators <, >, and >= have each been overloaded to apply to the type Money. (Hint: See Self-Test Exercise 13.)

  - b. The following member function has been added to the class definition. (We show the function declaration as it should appear in the class definition. The definition of the function itself will include the qualifier Money::.)

    ```
    Money percent(int percent_figure) const;
    //Returns a percentage of the money amount in the
    //calling object. For example, if percent_figure is 10,
    //then the value returned is 10% of the amount of
    //money represented by the calling object.
    ```

    For example, if purse is an object of type Money whose value represents the amount $100.10, then the call purse.percent(10); returns 10% of $100.10; that is, it returns a value of type Money that represents the amount $10.01.
