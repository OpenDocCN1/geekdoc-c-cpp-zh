```
vector<int> a_vector( 10 );
a_vector.push_back( 10 ); // add a new element to the vector
```

The vector will be resized so that it will have a new size, 11.

# Maps

We've already talked a little bit about the idea of a map—taking one value and using it to look up another. This comes up all the time in programming—implementing an email address book where you look up an address by a name, looking up account information by account number, or allowing a user to log in to a game.

The STL provides a very convenient map type, which allows you to specify the types of the key and the value. For example, a data structure to hold a simple email address book, similar to the one you may have created as part of the exercises in the last chapter, could be implemented like this:

```
#include <map>
#include <string>

using namespace std;

map<string, string> name_to_email;
```

Here, we need to tell the map data structure about two different types—the first type, string, is for the key, and the second type, also a string, is for the value, which in this case is an email address.

One great feature of the STL map is that when you actually use the map, you can use the same syntax as an array!

To add a value to a map, you'd treat it like an array, except instead of using an integer you use the key type:

```
name_to_email[ "Alex Allain" ] = "webmaster@cprogramming.com";
```

To get a value out of a map is almost exactly the same:

```
cout << name_to_email[ "Alex Allain" ];
```

How's that for convenient! All the simplicity of using an array but the ability to store any type. Even better, unlike with vectors, you don't even need to set the size of the map before you use the [] operator to add elements.

You can also easily remove items from a map.

Let's say you don't want to email me anymore—you can just remove me from your address book with the erase method:

```
name_to_email.erase( "Alex Allain" );
```