# How It Works

The first action in main() is to define a suitable map object:

```
map<Person^, String^>^ phonebook = gcnew map<Person^, String^>();
```

This map stores an object that combines a handle to a Person object as the key, and a handle to a String object as the associated object. Because this is an STL/CLR map, elements in the map are of type map<Person^, String^>::value_type; for a native STL map the elements would typically be of type pair<Person, String>.

Next, you define somewhere to store an input response:

```
String^ answer;
```

The Console::ReadLine() function that you will use to obtain input from the standard input stream always reads a line of input as a String object, so it's convenient to store a response as type String^.

Within the while loop that loads the map with new entries, you obtain a response to the first prompt like this:

```
answer = Console::ReadLine()->Trim();
```

The Console::ReadLine() call reads a line of input as a String object, and you call the Trim() function for the object returned to eliminate leading and trailing spaces. The result is stored in answer and the first character will be the input response.

You check for L'n' or L'N' being entered as the response, like this:

```
if(Char::ToUpper(answer[0]) == L'N')
break;
```

This uses the ToUpper() function in the Char class to convert the first character in answer to uppercase before comparing it to L'N'. If the response is negative, you exit the loop. As it is coded, entering any response other than L'n' or L'N' is interpreted as L'Y'. To remove this anomaly, you could add this if statement following the one above:

```
if(Char::ToUpper(answer[0]) != L'Y')
{
    Console::WriteLine(L"\"0\" response is not valid. Try again.*", answer[0]);
    continue;
}
```

With this amendment, you output a message and go to the next iteration, if an invalid response is entered.

If the response in answer is not in the negative, you call the addEntry() helper function to add a new entry to the map. The first statement in addEntry() defines a variable you will use to store a new map entry:

```
map<Person^, String^>::value_type entry; // Stores a phone book entry
```