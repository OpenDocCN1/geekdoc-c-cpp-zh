# How It Works

You define a map container in main() like this:

```
map<Person, string> phonebook;
```

The object in an entry in the map is a string containing a phone number, and the key is a Person object.

You load up the map initially in a while loop:

```
while(true)
{
    cout << "Do you want to enter a phone book entry(Y or N): ";
    cin >> answer;
    cin.ignore(); // Ignore newline in buffer
    if(toupper(answer) == 'N')
        break;
    if(toupper(answer) != 'Y')
    {
        cout << "Invalid response. Try again." << endl;
        continue;
    }
    addEntry(phonebook);
}
```

You check whether an entry is to be read by reading a character from the standard input stream.

Reading a character from cin leaves a newline character in the buffer, and this can cause problems for subsequent input. Calling cin.ignore() for cin ignores the next character so that subsequent input will work properly. If 'n' or 'N' is entered, the loop is terminated. When 'y' or 'Y' is entered, an entry is created by calling the helper function addEntry() that is coded like this:

```
void addEntry(map<Person, string>& book)
{
    string number;
    Person person = getPerson();
    cout << "Enter the phone number for *"
         << person.getName() << ": ";
    getline(cin, number);
    auto entry = make_pair(person, number);
    auto pr = book.insert(entry);
    if(pr.second)
        cout << "Entry successful." << endl;
    else
    {
        cout << "Entry exists for " << person.getName()
             << ". The number is " << pr.first->second << endl;
    }
}
```