
## How It Works

You define a map container in main() like this:

```cpp
map<Person, string> phonebook;
```

The object in an entry in the map is a string containing a phone number, and the key is a Person object.

You load up the map initially in a while loop:

```cpp
while(true)
{
  cout << "Do you want to enter a phone book entry (Y or N): * ";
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

You check whether an entry is to be read by reading a character from the standard input stream. Reading a character from `cin` leaves a newline character in the buffer, and this can cause problems for subsequent input. Calling `ignore()` for `cin` ignores the next character so that subsequent input will work properly. If 'n' or 'N' is entered, the loop is terminated. When 'y' or 'Y' is entered, an entry is created by calling the helper function `addEntry()` that is coded like this:

```cpp
void addEntry(map<Person, string>& book)
{
  string number;
  Person person = getPerson();
  cout << "Enter the phone number for "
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

Note that the parameter for addEntry() is a reference. The function modifies the container that is passed as the argument, so the function must have access to the original object. In any event, even if only access to the container argument was needed, it is important not to allow potentially very large objects, such as a map container, to be passed by value, because this can seriously degrade performance.

The process for adding an entry is essentially as you have seen in the previous section. The getPerson() helper function reads a first name and a second name, and then returns a Person object that is created using the names. The getName() member of the Person class returns a name as a string object, so you use this in the prompt for a number. Calling the make_pair() function returns a pair<Person, string> object that you store in entry, and the auto keyword avoids the necessity of explicitly spelling out the type. You then call insert() for the container object, and store the object returned in pr. The pr object enables you to check that the entry was successfully inserted into the map by testing its bool member. The pr variable is of type pair<map<Person,string>::iterator,bool>, but the auto keyword works out that for you from the initial value. The first member of pr provides access to the entry, whether it's an existing entry or the new entry, and you use this to output a message when insertion fails.

After initial input is complete, a while loop provides the mechanism for querying and modifying the phone book. The switch statement in the body of the loop decides the action to be taken, based on the character that is entered and stored in answer. Querying the phone book is managed by the getEntry() function:

```cpp
void getEntry(map<Person, string>& book)
{
    Person person = getPerson();
    auto iter = book.find(person);
    if(iter == book.end())
        cout << "No entry found for " << person.getName() << endl;
    else
        cout << " The number for " << person.getName()
             << " is " << iter->second << endl;
}
```

A Person object is created from a name that is read from the standard input stream by calling the getPerson() function. The Person object is then used as the argument to the find() function for the map object. This returns an iterator of type map<Person,string>::const_iterator that either points to the required entry, or points to one past the last entry in the map. If an entry is found, accessing the second member of the pair pointed to by the iterator provides the number corresponding to the Person object key.

The deleteEntry() function deletes an entry from the map. The process is similar to that used in the getEntry() function, the difference being that when an entry is found by the find() function, the erase() function is called to remove it. You could use another version of erase() to do this, in which case the code would be like this:

```cpp
void deleteEntry(map<Person, string>& book)
{
    Person person = getPerson();
    if(book.erase(person))
        cout << person.getName() << " erased." << endl;
    else
        cout << "No entry found for " << person.getName() << endl;
}
```

The code turns out to be much simpler if you pass the key to the erase() function.

The listEntries() function lists the contents of a phone book:

```cpp
void listEntries(map<Person, string>& book)
{
    if(book.empty())
    {
        cout << "The phone book is empty." << endl;
        return;
    }
    cout << setiosflags(ios::left); // Left justify output
    for(auto iter = book.begin(); iter != book.end(); iter++)
    {
        cout << setw(30) << iter->first.getName()
             << setw(12) << iter->second << endl;
    }
    cout << resetiosflags(ios::right); // Right justify output
}
```

After an initial check for an empty map, the entries are listed in a for loop using an iterator whose type is determined from the initial value. The output is left-justified by the setiosflags manipulator to produce tidy output. This remains in effect until the resetiosflags manipulator is used to restore right-justification.

## Using a Multimap Container

A multimap container works very much like the map container, in that it supports the same range of functions — except for the subscript operator, which you cannot use with a multimap. The principle difference between a map and a multimap is that you can have multiple entries with the same key in a multimap, and this affects the way some of the functions behave. Obviously, with the possibility of several keys having the same value, overloading the operator[]() function would not make much sense for a multimap.

The insert() function flavors for a multimap are a little different from the insert() functions for a map. The simplest version of insert() that accepts a pair<Key, T> object as an argument, returns an iterator pointing to the entry that was inserted in the multimap. The equivalent function for a map returns a pair object, because this provides an indication of when the key already exists in the map and the insertion is not possible; of course, this cannot arise with a multimap. A multimap also has a version of insert() with two arguments: the second being the pair to be inserted, and the first being an iterator pointing to the position in the multimap from which to start searching for an insertion point. This gives you some control over where a pair will be inserted when the same key already exists. This version of insert() also returns an iterator pointing to the element that was inserted. The third version of insert() accepts two iterator arguments that specify a range of elements to be inserted from some other source.

When you pass a key to the erase() function for a multimap, it erases all entries with the same key, and the value returned indicates how many entries were deleted. The significance of having a version of erase() available that accepts an iterator as an argument should now be apparent — it allows you to delete a single element. You also have a version of erase() available that accepts two iterators to delete a range of entries.

The find() function can only find the first element with a given key in a multimap. You really need a way to find several elements with the same key and the lower_bound(), upper_bound(), and equal_range() functions provide you with a way to do this. For example, given a phonebook object that is type

```cpp
multimap<Person, string>
```

rather than type map<Person, string>, you could list the phone numbers corresponding to a given key like this:

```cpp
Person person = Person("Jack", "Jones");
auto iter = phonebook.lower_bound(person);
if(iter == phonebook.end())
{
    cout << "There are no entries for " << person.getName() << endl;
}
else
{
    cout << "The following numbers are listed for " << person.getName() << ":*" << endl;
    for ( ; iter != phonebook.upper_bound(person) ; iter++)
    cout << iter->second << endl;
}
```

It's important to check the iterator returned by the lower_bound() function. If you don't, you could end up trying to reference an entry one beyond the last entry.

## MORE ON ITERATORS

The iterator header defines several templates for iterators that transfer data from a source to a destination. Stream iterators act as pointers to a stream for input or output, and they enable you to transfer data between a stream and any source or destination that works with iterators, such as an algorithm. Inserter iterators can transfer data into a basic sequence container. The iterator header defines two stream iterator templates, istream_iterator<T> for input streams and ostream_iterator<T> for output streams, where T is the type of object to be extracted from, or written to, the stream. The header also defines three inserter templates, inserter<>, back_inserter<T> and front_inserter<T>, where T is the type of sequence container in which data is to be inserted.

Let's explore some of these iterators in a little more depth.

## Using Input Stream Iterators

Here's an example of how you create an input stream iterator:

```cpp
istream_iterator<int> numbersInput(cin);
```
