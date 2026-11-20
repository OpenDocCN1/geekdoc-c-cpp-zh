
```
int findSmallestRemainingElement (int array[], int size, int index)
{
    int index_of_smallest_value = index;
    for (int i = index + 1; i < size; i++)
    {
        if ( array[ i ] < array[ index_of_smallest_value ] )
        {
            index_of_smallest_value = i;
        }
    }
    return index_of_smallest_value;
}
```

```
void sort (int array[], int size)
{
    for ( int i = 0; i < size; i++ )
    {
        int index = findSmallestRemainingElement ( array, size, i );
        swap ( array, i, index );
    }
}
```

Finally, we need to implement the swap function. Since a function can modify the original array that is passed to it, we can do this simply by exchanging the two values, using a temporary variable to hold the first value that is overwritten:

```
void swap (int array[], int first_index, int second_index)
{
    int temp = array[ first_index ];
    array[ first_index ] = array[ second_index ];
    array[ second_index ] = temp;
}
```

Since the original array passed into the swap function can be modified directly, that's all there is to it.

To prove that this sort algorithm works, you can fill an array with randomly generated data and then sort it. Here's the full listing:

```
#include <cstdlib>
#include <ctime>
#include <iostream>

using namespace std;

int findSmallestRemainingElement (int array[], int size, int index);
void swap (int array[], int first_index, int second_index);

void sort (int array[], int size)
{
    for ( int i = 0; i < size; i++ )
    {
        int index = findSmallestRemainingElement ( array, size, i );
        swap ( array, i, index );
    }
}
```

```
int findSmallestRemainingElement (int array[], int size, int index)
{
    int index_of_smallest_value = index;
    for (int i = index + 1; i < size; i++)
    {
        if ( array[ i ] < array[ index_of_smallest_value ] )
        {
            index_of_smallest_value = i;
        }
    }
    return index_of_smallest_value;
}
```

```
void swap (int array[], int first_index, int second_index)
{
    int temp = array[ first_index ];
    array[ first_index ] = array[ second_index ];
    array[ second_index ] = temp;
}
```

```
// small helper method to display the before and after arrays
void displayArray (int array[], int size)
{
    cout << "{";
    for ( int i = 0; i < size; i++ )
    {
        // you'll see this pattern a lot for nicely formatting
        // lists--check if we're past the first element, and
        // if so, append a comma
        if ( i != 0 )
        {
            cout << ", ";
        }
        cout << array[ i ];
    }
    cout << "}";
}

int main ()
{
    int array[ 10 ];
    srand( time( NULL ) );
    for ( int i = 0; i < 10; i++ )
    {
        // keep the numbers small so they're easy to read
        array[ i ] = rand() % 100;
    }
    cout << "Original array: ";
    displayArray( array, 10 );
    cout << "\n";

    sort( array, 10 );
    cout << "Sorted array: ";
    displayArray( array, 10 );
    cout << "\n";
}
```

Sample Code 32: insertion_sort.cpp

The sorting algorithm you just learned, called **insertion sort**, is not the fastest algorithm for sorting numbers, but it has one advantage: it's pretty simple to understand and to implement. If you were going to use your sorting algorithm on a very large data set, you might choose an algorithm that was a faster but more difficult to implement and understand. These are the kinds of tradeoffs you will face as a programmer. In many cases, the answer is that the easiest algorithm to implement is also the best, but if you are serving millions of visitors to a website every day, the easiest algorithm isn't going to cut it. It's up to you to make informed decision about which algorithm to use, based on the amount of data you expect to see, and the importance of the algorithm completing quickly. If you can run a batch job overnight, it's OK to be a bit slower, but if you need to respond in real time to a user's search (like Google) it's not OK.

As you can see, arrays provide us with a lot of power—we can work with and organize lots more data than we had in the past. There are still a few problems for us to solve though. What if we want to associate multiple different but related values together, rather than storing just a single value? Arrays help us organize distinct pieces of data, but they don't help us organize data that belongs together. We'll see the way to solve this problem in the next chapter, on structures.

A second problem is that arrays provide a fixed amount of memory—lots of it, if we need it—but it's determined once, when you're writing the program. If you want to write a program that can store and work with unlimited amounts of data, a fixed size array won't cut it. We'll soon talk about solutions to this problem as well.

Despite these limitations, arrays are a tremendous improvement, and the idea of using indices to access data will show up all the time.

## Quiz yourself

- 1. Which of the following correctly declares an array?
  - A. `int anarray[ 10 ];`
  - B. `int anarray;`
  - C. `anarray[ 10 ];`
  - D. `array anarray[ 10 ];`

- 2. What is the index number of the last element of an array with 29 elements?
  - A. 29
  - B. 28
  - C. 0
  - D. Programmer-defined

- 3. Which of the following is a two-dimensional array?
  - A. `array anarray[ 20 ][ 20 ];`
  - B. `int anarray[ 20 ][ 20 ];`
  - C. `int array[ 20, 20 ];`
  - D. `char array[ 20 ];`

- 4. Which of the following correctly accesses the seventh element stored in foo, an array with 100 elements?
  - A. foo[ 6 ];
  - B. foo[ 7 ];
  - C. foo( 7 );
  - D. foo;

- 5. Which of the following properly declares a function that takes a two-dimensional array?
  - A. int func ( int x[][] );
  - B. int func ( int x[ 10 ][] );
  - C. int func ( int x[] );
  - D. int func ( int x[][ 10 ] );

(View solution on page 359)

## Practice problems

- 1. Turn the code that we wrote for insertionSort into an insertionSort function that works for any sized array.
- 2. Write a program that takes in 50 values and prints out the highest, the lowest, the average and then all 50 input values, one per line.
- 3. Write a program that detects if a list is sorted or not, and if it is not sorted, sort it.
- 4. Write a small tic-tac-toe program that allows two players to play tic-tac-toe competitively. Your program should check to see if either player has won, or if the board is filled completely (with the game ending in a tie). Bonus: can you make your program detect if the game cannot be won by either side before the entire grid is filled?
- 5. Make your tic-tac-toe game into a version of connect-4 that allow boards bigger than 3 by 3 but requires 4-in-a-row to win. Allow the players to specify the size of the board while the program is running. (Hint: right now, you have to define your board to be a fixed size at compile time, so you may need to limit the maximum size of the board.)
- 6. Make a two-player checkers program that allows each player to make a move, and checks for legal moves and whether the game is over. Be sure to support kinging! Feel free to add support for any house rules that you use when you play. Consider making the kind of rules used an option at program startup.

## Chapter 11: Structures

### Associating multiple values together

Now that you can store a single value in an array, it's possible for you to write programs that deal with a lot of data. As you work with more data, there will be times that you have several pieces of data that are all associated together. For example, you might want to store screen coordinates (x and y values) for players in a videogame along with their names. Right now, you could do that with three separate arrays:

```
int x_coordinates[ 10 ];
int y_coordinates[ 10 ];
string names[ 10 ];
```

But you'd have to remember that each array is matched up with another, so if you moved the position of an element in one of the arrays, you would have to move the associated element in the other two arrays.

This would also get pretty unwieldy when you need to keep track of a fourth value. You'd have add another array and keep it in sync with the original three. Fortunately, the people who design programming languages are not masochists, so there is a better way of associating values together: structures. Structures allow you to store different values in variables under the same variable name. Structures are useful whenever several pieces of data need to be grouped together.

### Syntax

The format for defining a structure is

```
struct SpaceShip
{
    int x_coordinate;
    int y_coordinate;
    string name;
};// <-- Notice that pesky semicolon; you must include it
```

Here, SpaceShip is the name of the particular type of structure that we are defining. In other words, you have created your own type, just like double or int, which you can use to declare a variable, like so:

```
SpaceShip my_ship;
```

The names x_coordinate, y_coordinate and name are the fields of our new type. Wait, fields, what does that mean exactly?

Here's the story: we've just created a compound type—a variable that stores multiple values that are all associated with each other (like two screen coordinates, or a first and last name). The way you tell the variable which one of those values you want is by naming the field you want to access. It's like having two separate variables with different names, except that the two variables are grouped together and you have a consistent way of naming them. You can think of a structure as a form (think driver's license application) with fields—the form stores a lot of data, and each field of the form is a particular piece of that related data. Declaring a structure is the way to define the form, and declaring a variable of that structure's type creates a copy of that form that you can fill out and use to store a bunch of data.
