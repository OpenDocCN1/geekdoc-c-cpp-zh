such as string, double, or Time. In other languages, this is often called an associative array. The Hashtable class provides this functionality by internally maintaining two object arrays, one for the keys you're mapping from and one for the values you're mapping to. When you insert a key/value pair into a Hashtable, it automatically tracks which key belongs to which value and enables you to retrieve the value that is associated with a specified key quickly and easily. There are some important consequences of the design of the Hashtable class:

+   A Hashtable cannot contain duplicate keys. If you call the Add method to add a key that is already present in the keys array, you'll get an exception. You can, however, use the square brackets notation to add a key/value pair (as shown in the following example), without danger of an exception, even if the key has already been added. You can test whether a Hashtable already contains a particular key by using the ContainsKey method.

+   Internally, a Hashtable is a sparse data structure that operates best when it has plenty of memory to work in. The size of a Hashtable in memory can grow quite quickly as you insert more elements.

+   When you use a foreach statement to iterate through a Hashtable, you get back a DictionaryEntry. The DictionaryEntry class provides access to the key and value elements in both arrays through the Key property and the Value properties.

Here is an example that associates the ages of members of my family with their names and then prints the information:

```
using System;
using System.Collections;
...
Hashtable ages = new Hashtable();
...
// fill the Hashtable
ages["John"] = 44;
ages["Diana"] = 45;
ages["James"] = 17;
ages["Francesca"] = 15;
...
// iterate using a foreach statement
// the iterator generates a DictionaryEntry object containing a key/value pair
foreach (DictionaryEntry element in ages)
{
    string name = (string)element.Key;
    int age = (int)element.Value;
    Console.WriteLine("Names: {0}, Age: {1}", name, age);
}
```

The output from this program is shown here:

Name: Diana, Age: 45
Name: James, Age: 17
Name: Francesca, Age: 15
Name: John, Age: 44