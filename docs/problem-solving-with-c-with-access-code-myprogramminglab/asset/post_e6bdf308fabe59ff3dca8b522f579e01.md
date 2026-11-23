
search(a, mid + 1, last, key, found, location);
does. So if the recursive call is correct, then the entire action is correct.
Thus, in both cases the function performs the correct action (assuming
that the recursive calls perform the correct action).

The function search passes all three of our tests, so it is a good recursive
function definition.

## Efficiency

The binary search algorithm is extremely fast compared to an algorithm that
simply tries all array elements in order. In the binary search, you eliminate about
half the array from consideration right at the start. You then eliminate a quarter,
then an eighth of the array, and so forth. These savings add up to a dramatically
fast algorithm. For an array of 100 elements, the binary search will never need
to compare more than 7 array elements to the key. A simple serial search could
compare as many as 100 array elements to the key and on the average will
compare about 50 array elements to the key. Moreover, the larger the array is, the
more dramatic the savings will be. On an array with 1000 elements, the binary
search will need to compare only about 10 array elements to the key value, as
compared to an average of 500 for the simple serial search algorithm.

An iterative version of the function search is given in Display 14.8. On
some systems, the iterative version will run more efficiently than the recursive
version. The algorithm for the iterative version was derived by mirroring the
recursive version. In the iterative version, the local variables first and last
mirror the roles of the parameters in the recursive version, which are also named
first and last. As this example illustrates, it often makes sense to derive a
recursive algorithm even if you expect to later convert it to an iterative algorithm.

### Iterative version

## DISPLAY 14.8 Iterative Version of Binary Search

### Function Declaration

```
void search(const int a[], int low_end, int high_end,
    int key, bool& found, int& location);
//Precondition: a[low_end] through a[high_end] are sorted in increasing
//order.
//Postcondition: If key is not one of the values a[low_end] through
//a[high_end], then found == false; otherwise, a[location] == key and
//found == true.
```

### Function Definition

```
void search(const int a[], int low_end, int high_end,
    int key, bool& found, int& location)
{
    int first = low_end;
    int last = high_end;
    int mid;
    found = false; //so far
    while ( (first <= last) && !(found) )
    {
       mid = (first + last)/2;
       if (key == a[mid])
       {
          found = true;
          location = mid;
       }
       else if (key < a[mid])
       {
          last = mid - 1;
       }
       else if (key > a[mid])
       {
          first = mid + 1;
       }
    }
}
```

## PROGRAMMING EXAMPLE A Recursive Member Function

A member function of a class can be recursive. Member functions can use recursion in the same way that ordinary functions do. Display 14.9 contains an example of a recursive member function. The class BankAccount used in that display is the same as the class named BankAccount that was defined in Display 10.6, except that we have overloaded the member function name update. The first version of update has no arguments and posts one year of simple interest to the bank account balance. The other (new) version of update takes an int argument that is some number of years. This member function updates the account by posting the interest for that many years. The new version of update is recursive; has one parameter, called years; and uses the following algorithm:

- If the number of years is 1, then //Stopping case: call the other function named update (the one with no arguments).
- If the number of years is greater than 1, then //Recursive case: make a recursive call to post years-1 worth of interest, and then call the other function called update (the one with no arguments) to post one more year’s worth of interest.

## DISPLAY 14.9 A Recursive Member Function

```
//Program to demonstrate the recursive member function update(years).
#include <iostream>
using namespace std;
//The class BankAccount in this program is an
//Class for a bank account: improved version of the class BankAccount
class BankAccount given in Display 10.6.
{
public:
BankAccount(int dollars, int cents, double rate);
//Initializes the account balance to $dollars.cents and
//Initializes the interest rate to rate percent.
BankAccount(int dollars, double rate);
//Initializes the account balance to $dollars.00 and
//Initializes the interest rate to rate percent.
BankAccount( );
//Initializes the account balance to $0.00 and
//Initializes the interest rate to 0.0%.
void update( );
//Postcondition:
//has been added to the account balance.
void update(int years);
//account balance. Interest is compounded annually.
double get_balance( );
//Returns the current account balance.
double get_rate( );
//Returns the current account interest rate as a percentage.
void output(ostream& outs);
//Precondition: If outs is a file output stream, then outs has already
//been connected to a file.
//Postcondition: Balance & interest rate have been written to the stream outs.
private:
double balance;
double interest_rate;
double fraction(double percent); //Converts a percentage to a fraction.
};
int main( )
{
BankAccount your_account(100, 5);
your_account.update(10);
cout.setf(ios::fixed);
cout.setf(ios::showpoint);
cout.precision(2);
cout << "If you deposit $100.00 at 5% interest, then\n"
     << " in ten years your account will be worth $"
     << your_account.get_balance( ) << endl;
return 0;
}
void BankAccount::update( )
{
    balance = balance + fraction(interest_rate)*balance;
}
void BankAccount::update(int years)
{
    if (years == 1)
        update( );
    else if (years > 1)
    {
        update(years - 1);
        update( );
    }
}
```

<Definitions of the other member functions are given in Display 10.5 and Display 10.6, but you need not read those definitions in order to understand this example.>

## Sample Dialogue

If you deposit $100.00 at 5% interest, then
in ten years your account will be worth $162.89

It is easy to see that this algorithm produces the desired result by checking the three points given in the subsection entitled “Recursive Design Techniques.”

- 1. There is no infinite recursion: Each recursive call reduces the number of years by 1 until the number of years eventually becomes 1, which is the stopping case. So there is no infinite recursion.

- 2. Each stopping case performs the correct action for that case: The one stopping case is when years==1. This case produces the correct action, since it simply calls the other overloaded member function called update, and we checked the correctness of that function in Chapter 10.

- 3. For the cases that involve recursion, if all recursive calls perform correctly, then the entire case performs correctly: The recursive case—that is, years>1—works correctly, because if the recursive call correctly posts years-1 worth of interest, then all that is needed is to post one additional year’s worth of interest and the call to the overloaded zero-argument version of update will correctly post one year’s worth of interest. Thus, if the recursive call performs the correct action, then the entire action for the case of years>1 will be correct.

In this example, we have overloaded update so that there are two different functions named update: one that takes no arguments and one that takes single argument. Do not confuse the calls to the two functions named update. These are two different functions that, as far as the compiler is concerned, just coincidentally happen to have the same name. When the definition of the function update with one argument includes a call to the version of update that takes no arguments, that is not a recursive call. Only the call to the version of update with the exact same function declaration is a recursive call. To see what is involved here, note that we could have named the version of update that takes no argument post_one_year(), instead of naming it update(), and then the definition of the recursive version of update would read as follows:

```
void BankAccount::update(int years)
{
    if (years == 1)
    {
        post_one_year();
    }
    else if (years > 1)
    {
        update(years - 1);
        post_one_year();
    }
}
```

## Recursion and Overloading

Do not confuse recursion and overloading. When you overload a function name, you are giving two different functions the same name. If the definition of one of these two functions includes a call to the other, that is not recursion. In a recursive function definition, the definition of the function includes a call to the exact same function with the exact same definition, not to some other function that coincidentally uses the same name. It is not too serious an error if you confuse overloading and recursion, since they are both legal. It is simply a question of getting the terminology straight so that you can communicate clearly with other programmers and so that you understand the underlying processes.
