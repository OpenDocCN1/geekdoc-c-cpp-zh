```
int main()
{
   int count; // Loop counter

   // Define a vector object.
   vector<int> vect;

   // Use the size member function to get
   // the number of elements in the vector.
   cout << "vect starts with " << vect.size()
        << " elements.\n";

   // Use push_back to push values into the vector.
   for (count = 0; count < 10; count++)
      vect.push_back(count);

   // Display the size of the vector now.
   cout << "Now vect has " << vect.size()
        << " elements. Here they are:\n";

   // Use the [] operator to display each element.
   for (count = 0; count < vect.size(); count++)
      cout << vect[count] << " ";
   cout << endl;

   // Use the pop_back member function.
   cout << "Popping the values out of vect...\n";
   for (count = 0; count < 10; count++)
      vect.pop_back();

   // Display the size of the vector now.
   cout << "Now vect has " << vect.size() << " elements.\n";
   return 0;
}
```

**Program Output**
vect starts with 0 elements.
Now vect has 10 elements. Here they are:
0 1 2 3 4 5 6 7 8 9
Popping the values out of vect...
Now vect has 0 elements.

Notice the inclusion of the vector header file in line 4, which is required for the vector container: vectors are one of the simplest types of containers in the STL. In following chapters, you will see examples using other types of containers.

Videonotes
Storing Objects in a vector

# Iterators

In Program 16-13, the vector's elements were accessed by the container's member functions. Iterators may also be used to access and manipulate container elements. Program 16-14 demonstrates the use of an iterator with a vector object.