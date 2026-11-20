
Although the code above demonstrates the use of the `string::operator+()` function, for performance reasons, you would use the following:

```
cout << names[i] << " aged " << ages[i] << '.' << endl;
```

This avoids the calls to the operator function and the creation of all the string objects that result from that.

In `main()`, you first create two arrays of `string` objects of length `count` with the statements:

```
const size_t count = 100;
string names[count];
string ages[count];
```

The `names` and `ages` arrays will store names and corresponding age values that are entered from the keyboard.

Within the `for` loop in `main()`, you read the first and second names separately using the `getline()` function template that is defined in the `string` header:

```
cout << endl << "Enter a first name or press Enter to end: ";
getline(cin, firstname, '\n');
if(firstname.empty())
{
    listnames(names, ages, i);
    cout << "Done!" << endl;
    return 0;
}

cout << "Enter a second name: ";
getline(cin, secondname, '\n');
```

The `getline()` function allows an empty string to be read, something you cannot do using the `>>` operator with `cin`. The first argument to `getline()` is the stream that is the source of the input, the second argument is the destination for the input, and the third argument is the character that signals the end on the input operation. If you omit the third argument, entering `'\n'` will terminate the input process, so you could have omitted it here. You use the ability to read a string here as you test for an empty string in `firstname` by calling its `empty()` function. An empty string signals the end of input, so you call `listnames()` to output the data and end program execution.

When `firstname` is not empty, you continue with reading the second name into `secondname`, again using the `getline()` template function. You concatenate `firstname` and `secondname` using the `+` operator and store the result in `names[i]`, the currently unused element in the `names` array.

Finally in the loop, you read a string for the age of the person and store the result in `ages[i]`. The `for` loop limits the number of entries to `count`, which corresponds to the number of elements in the arrays. If you fall through the end of the loop, the arrays are full, so after displaying a message, you output the data that was entered.

## Accessing and Modifying Strings

You can access any character in a string object to read it or overwrite it by using the subscript operator, []. Here's an example:

```
string sentence("Too many cooks spoil the broth.");
for(size_t i = 0; i < sentence.length(); i++)
{
    if(' ' == sentence[i])
        sentence[i] = '*';
}
```

This just inspects each character in the sentence string in turn to see if it is a space, and if it is, replaces the character with an asterisk.

You can use the at() member function to achieve the same result as the [] operator:

```
string sentence("Too many cooks spoil the broth.");
for(size_t i = 0; i < sentence.length(); i++)
{
    if(' ' == sentence.at(i))
        sentence.at(i) = '*';
}
```

This does exactly the same as the previous fragment, so what's the difference between using [] and using at()? Well, subscripting is faster than using the at() function, but the downside is the validity of the index is not checked. If the index is out of range, the result of using the subscript operator is undefined. The at() function, on the other hand, is a bit slower, but it does check the index, and if it is not valid, the function will throw an out_of_range exception. You would use the at() function when there is the possibility of the index value being out of range, and in this situation, you should put the code in a try block and handle the exception appropriately. If you are sure index out of range conditions cannot arise, then use the [] operator.

You can extract a part of an existing string object as a new string object. For example:

```
string sentence("Too many cooks spoil the broth.");
string substring = sentence.substr(4, 10); // Extracts "many cooks"
```

The first argument to the substr() function is the first character of the substring to be extracted, and the second argument is the count of the number of characters in the substring.

By using the append() function for a string object, you can add one or more characters to the end of the string. This function comes in several versions; there are versions that append one or more of a given character, a string literal, or a string object to the object for which the function is called. For example:

```
string phrase("The higher");
string word("fewer");
phrase.append(1, ' '); // Append one space
phrase.append("the "); // Append a string literal
phrase.append(word); // Append a string object
phrase.append(2, '!'); // Append two exclamation marks
```

After executing this sequence, phrase will have been modified to "The higher the fewer!". With the version of append() with two arguments, the first argument is the count of the number of times the character specified by the second argument is to be appended. When you call append(), the function returns a reference to the object for which it was called, so you could write the four append() calls above in a single statement:

```
phrase.append(1, ' ').append("the ").append(word).append(2, '!');
```

You can also use append() to append part of a string literal or part of a string object to an existing string:

```
string phrase("The more the merrier.");
string query("Any");
query.append(phrase, 3, 5).append(1, '?');
```

The result of executing these statements is that query will contain the string "Any more?". In the last statement, the first call to the append() function has three arguments:

- The first argument, phrase, is the string object from which characters are to be extracted and appended to query.
- The second argument, 3, is the index position of the first character to be extracted.
- The third argument, 5, is the count of the total number of characters to be appended.

Thus, the substring " more" is appended to query by this call. The second call for the append() function appends a question mark to query.

When you want to append a single character to a string object, you could use the push_back() function as an alternative to append(). Here's how you would use that:

```
query.push_back('*');
```

This appends an asterisk character to the end of the query string.

Sometimes, adding characters to the end of a string just isn't enough. There will be occasions when you want to insert one or more characters at some position in the interior of a string. The various flavors of the insert() function will do that for you:

```
string saying("A horse");
string word("blind");
string sentence("He is as good as gold.");
string phrase("a wink too far");
saying.insert(1, " "); // Insert a space character
saying.insert(2, word); // Insert a string object
saying.insert(5, "blind", 3); // Insert 3 characters of a string literal
saying.insert(5, word.begin(), word.begin() + 3);
saying.insert(5, sentence, 2, 15); // Insert part of a string at position 5
saying.insert(20, phrase, 0, 9); // Insert part of a string at position 20
saying.insert(29, " ").insert(30, "a poor do", 0, 2);
```

I'm sure you'll be interested to know that after executing the statements above, saying will contain the string "A nod is as good as a wink to a blind horse". The parameters to the various versions of `insert()` are:

| FUNCTION PROTOTYPE | DESCRIPTION |
|---|---|
| `string& insert(size_t index, const char* pstring)` | Inserts the null-terminated string `pstring` at position index. |
| `string& insert(size_t index, const string& astring)` | Inserts the string object `astring` at position index. |
| `string& insert(size_t index, const char* pstring, size_t count)` | Inserts the first `count` characters from the null-terminated string `pstring` at position index. |
| `string& insert(size_t index, size_t count, char ch)` | Inserts `count` copies of the character `ch` at position index. |
| `string& insert(size_t index, size_t start, const string& astring, size_t start, size_t count)` | Inserts `count` characters from the string object `astring`, beginning with the character at position `start`; the substring is inserted at position index. |

In each of these versions of `insert()`, a reference to the string object for which the function is called is returned; this allows you to chain calls together, as in the last statement in the code fragment.

This is not the complete set of `insert()` functions, but you can do everything you need with those in the table. The other versions use iterators as arguments, and you'll learn about iterators in Chapter 10.

You can interchange the strings encapsulated by two `string` objects by calling the `swap()` member function. For example:

```
string phrase("The more the merrier.");
string query("Any");
query.swap(phrase);
```

This results in `query` containing the string "The more the merrier." and `phrase` containing the string "Any". Of course, executing `phrase.swap(query)` would have the same effect.
