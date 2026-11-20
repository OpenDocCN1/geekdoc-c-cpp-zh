```
people->push_back(person);
}
// Output the contents of the vector
Console::WriteLine(L"\nThe persons in the vector are:");
for each(Person^ person in people)
Console::WriteLine(L"", person);
}
return 0;
```

code snippet Ex10_16.cpp

Here is a sample of output from this program:

```
Enter a first name or press Enter to end: Marilyn
Enter a second name: Monroe
Enter a first name or press Enter to end: Nicole
Enter a second name: Kidman
Enter a first name or press Enter to end: Judy
Enter a second name: Dench
Enter a first name or press Enter to end: Sally
Enter a second name: Field
Enter a first name or press Enter to end:

The persons in the vector are:
Marilyn Monroe
Nicole Kidman
Judy Dench
Sally Field
```

# How It Works

You create the vector container on the CLR heap like this:

```
vector<Person^>^ people = gcnew vector<Person^>();
```

The template type argument is Person^, which is a handle to a Person object. The container is also created on the CLR heap, so the people variable is a handle of type vector<Person^>^.

You create three handles for use as working storage in the input process:

```
String^ first;    // Stores a first name
String^ second;   // Stores a second name
Person^ person;   // Stores a Person
```

The first two refer to String objects, and the third is a handle to a Person object.

You read names from the standard input stream, and create Person objects in an indefinite while loop:

```
while(true)
{
Console::Write(L"Enter a first name or press Enter to end: ");
first = Console::ReadLine();
if(0 == first->Length)
```