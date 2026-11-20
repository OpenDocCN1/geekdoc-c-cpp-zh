
This displays the sentence string on a line by itself. You can also read a string into a string object like this:

```
cin >> sentence;
```

Reading from cin in this way ignores leading whitespace until a non-whitespace character is found, and input ends when you enter a space after one or more non-whitespace characters. You will often want to read text into a string object that includes spaces and may span several lines. In this case, the getline() function template that is defined in the string header file is much more convenient. For example:

```
getline(cin, sentence, '*');
```

This template function is specifically for reading data from a stream into a string or wstring object. The first argument is the stream that is the source of input, which doesn't have to be cin; the second argument is the object that is to receive the input; and the third argument is the character that terminates input. Here, the terminating character is '*', so this statement reads a string including any characters that are not * into sentence from cin. Input ends when an asterisk is read from the stream.

If you don't specify an initial string literal when you create a string object, the object will contain an empty string:

```
string str; // Create an empty string
```

Calling length() for a string will return zero.

Another possibility is to initialize a string object with a single character repeated a number of times:

```
string bees(7, 'b'); // String is "bbbbbbb"
```

The first argument to the constructor is the number of repetitions of the character specified by the second argument. Note that you can't use uniform initialization here because of the rules for constructor selection with a constructor initialization list.

Finally, you can initialize a string object with all or part of another string object:

```
string letters (bees);
```

The letters object will be initialized with the string from bees.

To select part of a string object as initializer, you call the string constructor with three arguments; the first is the string object that is the source of the initializing string, the second is the index position of the first character to be selected, and the third argument is the number of characters to be selected. Here's an example:

```
string sentence ("This sentence is false.");
string part (sentence, 5, 11);
```

The part object will be initialized with 11 characters from sentence beginning with the sixth character (the first character is at index position 0). Thus, part will contain "sentence is".

## Concatenating Strings

Of course, you can create arrays of `string` objects and initialize them using the usual notation. For example:

```
string animals[] { "dog", "cat", "horse", "donkey", "lion" };
```

This creates an array of five `string` objects initialized with the string literals between the braces.

Perhaps the most common operation with strings is joining two strings to form a single string. You can use the `+` operator to join string objects or a `string` object with a string literal. Here are some examples:

```
string sentence1( "This sentence is false." );
string sentence2( "Therefore the sentence above must be true!" );
string combined; // Create an empty string
sentence1 = sentence1 + "\n"; // Append string containing newline
combined = sentence1 + sentence2; // Join two strings
cout << combined << endl; // Output the result
```

The first three statements create string objects. The next statement appends "\n" to `sentence1` and stores the result in `sentence1`. The next statement joins `sentence1` and `sentence2` and stores the result in `combined`. The last statement outputs `combined`. Executing these statements will result in the following output:

This sentence is false.
Therefore the sentence above must be true!

String concatenation using the `+` operator is possible because the `string` class implements `operator+()`. This implies that one of the operands must be a `string` object, so you can't use the `+` operator to join two string literals. Keep in mind that each time you use the `+` operator, you are creating a new `string` object, which involves a certain amount of overhead. However, the `string` class does use move semantics where possible.

You can use the `+` operator to join a character to a `string` object, so you could have written the fourth statement in the previous code fragment as:

```
sentence1 = sentence1 + '\n'; // Append newline character to string
```

The `string` class implements `operator+=()` such that the right operand can be a string literal, a `string` object, or a single character. You could write the previous statement as,

```
sentence1 += '\n';
```

or:

```
sentence1 += "\n";
```

There is a difference between using the `+=` operator and using the `+` operator. As I said, the `+` operator creates a new `string` object containing the combined string. The `+=` operator appends the string or character that is the right operand to the `string` object that is the left operand, so the `string` object is modified directly and no new object is created.

Let's exercise some of what I have described in an example.

## TRY IT OUT Creating and Joining Strings

This is a simple example that reads names and ages from the keyboard and then lists what you entered. Here's the code:

```
// Ex8_14.cpp
// Creating and joining string objects
#include <iostream>
#include <string>
using std::cout;
using std::endl;
using std::string;

// List names and ages
void listnames(string names[], string ages[], size_t count)
// void listnames(string *names, string *ages, size_t count)
{
    cout << "The names you entered are: " << endl;
    for(size_t i {}; i < count && !names[i].empty(); ++i)
        cout << " names[" << i << "] = " << names[i] << '.' << endl;
}

int main()
{
    const size_t count {100};
    string names[count];
    string ages[count];
    string firstname;
    string secondname;

    for(size_t i {}; i < count; ++i)
    {
        cout << "Enter a first name or press Enter to end: ";
        std::getline(std::cin, firstname, '\n');
        if(firstname.empty())
        {
            listnames(names, ages, i);
            cout << "Done!" << endl;
            return 0;
        }

        cout << "Enter a second name: ";
        std::getline(std::cin, secondname, '\n');
        names[i] = firstname + ' ' + secondname;
        cout << "Enter " + firstname + "'s age: ";
        std::getline(std::cin, ages[i], '\n');
    }

    cout << "No space for more names." << endl;
    listnames(names, ages, count);
    return 0;
}
```

ages would usually be an array of integers but I made it an array of strings here just to use more strings. The example produces output similar to the following:

```
Enter a first name or press Enter to end: Marilyn
Enter a second name: Munroe
Enter Marilyn's age: 26
Enter a first name or press Enter to end: Tom
Enter a second name: Crews
Enter Tom's age: 45
Enter a first name or press Enter to end: Arnold
Enter a second name: Weissenegger
Enter Arnold's age: 52
Enter a first name or press Enter to end:

The names you entered are:
Marilyn Munroe aged 26.
Tom Crews aged 45.
Arnold Weissenegger aged 52.
Done!!
```

## How it Works

The listnames function lists names and ages stored in arrays that are passed as the first two arguments. The third argument is a count of the number of elements in the arrays. Listing of the data occurs in a loop:

```
for(size_t i {}; i < count && !names[i].empty(); ++i)
    cout << names[i] << " aged " << ages[i] << '.' << endl;
```

The loop condition is a belt-and-braces control mechanism in that it not only checks that the index i is less than count that is passed as the third argument, but it also calls empty() for the current element to verify that it is not an empty string. The single statement in the body of the loop concatenates the current string in names[i] with the literal " aged ", the ages[i] string, and the character '.', and it writes the resultant string to cout. The expression concatenating the strings is equivalent to:

```
names[i].operator+(" aged ").operator+(ages[i]).operator+('.')
```

Each call of the operator+() function returns a new string object. Thus, the expression demonstrates combining a string object with a string literal, a string object with another string object, and a string object with a character literal.

Although the preceding code demonstrates the string::operator+() function, for performance reasons, it would be better to use the following:

```
cout << names[i] << " aged " << ages[i] << '.' << endl;
```

This avoids the calls to the operator function and the creation of string objects that result from that.

In main(), you create two arrays that can store count objects of type string:

```
const size_t count {100};
string names[count];
string ages[count];
```

The names and ages arrays store names and corresponding age values that are entered from the keyboard.
