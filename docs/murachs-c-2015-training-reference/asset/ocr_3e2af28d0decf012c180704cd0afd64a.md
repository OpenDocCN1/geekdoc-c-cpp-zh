# How to work with a sorted list

You can also implement a collection by using the SortedList<> class that's described in figure 8-16. Since the SortedList class exists in both the System.Collections and System.Collections.Generic namespaces, you need to make sure to code the correct using directive when working with the SortedList<> class. The examples in this figure work with the SortedList<> class from the System.Collections.Generic namespace.

A sorted list is useful when you need to look up values in the list based on a key value. If, for example, a sorted list consists of item numbers and unit prices, the keys are the item numbers. Then, the list can be used to look up the unit price for any item number. In other words, the key acts as an index to the sorted list.

The keys in a sorted list along with their corresponding values are typically referred to as key/value pairs. That's because each item is created from a KeyValuePair<> structure that consists of two properties: Key and Value. Here, the Value property can store value types or reference types.

Like a list, you can set the initial capacity of a sorted list by specifying the number of elements in parentheses when the list is created. Then, if the number of elements in the list exceeds the capacity as the program executes, the capacity is automatically doubled.

The examples in part 1 of this figure show three ways to create and load a sorted list. In the first example, the first statement creates the sorted list and the next four statements use the Add method to add an element to the list. When you add an element to a sorted list, you specify the key along with the value associated with that key. In this example, the keys are the names of employees, and the values are the sales totals for those employees. Note that as elements are added, the sorted list automatically sorts itself by key values.

Instead of using the Add method to add elements to the sorted list, the second example uses a collection initializer. Notice that because each element of a sorted list consists of two values, each element is enclosed in braces within the outer braces.

The third example also uses a collection initializer. In this case, though, a new feature of C# 2015 called an index initializer is also used. When you use an index initializer, you don't code the key and value within braces. Instead, you code the key within brackets and you follow it with an equals sign and the value that's associated with that key. Although this may seem like a minor variation, this syntax is more in keeping with the way you refer to other indexes.