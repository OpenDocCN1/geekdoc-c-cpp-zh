You can permanently set the alignment of padded text by calling the `setf` member function of `cout`. You can pass in flags to the `setf` function for left or right with the flags `ios_base::left` or `ios_base::right`.

```
cout.setf( ios_base::left );
```

As with `fill`, this call returns the previous value so that you can later restore it if you want to.

Try adding the above call to `setf` to the previous example to see the difference in formatting.

# Putting your knowledge of iomanip together

Let's put together some of the previous methods and write code that prints first and last names into two columns, making sure that the two columns are nicely aligned, like this:

```
Joe Smith
Tonya Malligans
Jerome Noboggins
Mary Suzie-Purple
```

We need to set the width of the columns correctly, just a bit larger than the largest element in each column. We can loop through the code and find the maximum length and then use `setw` with the maximum length (optionally adding some padding) to display the names. Let's see the code that does it:

```
#include <iostream>
#include <vector>
#include <iomanip>
using namespace std;
struct Person
{
    Person (
        const string& firstname,
        const string& lastname
        ) : _firstname( firstname )
        , _lastname( lastname )
    {}
    string _firstname;
    string _lastname;
};
int main ()
{
    vector<Person> people;
    people.push_back( Person( "Joe", "Smith" ) );
    people.push_back( Person( "Tonya", "Malligans" ) );
    people.push_back( Person( "Jerome", "Noboggins" ) );
    people.push_back( Person( "Mary", "Suzie-Purple" ) );
```