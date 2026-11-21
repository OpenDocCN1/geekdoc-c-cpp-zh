# DISPLAY 17.4 Interface for the Class Template GenericList (part 2 of 2)

```
30     bool full( ) const;
31     //Returns true if the list is full.
32
33     void erase( );
34     //Removes all items from the list so that the list is empty.
35
36     friend ostream& operator <<(ostream& outs,
37             const GenericList<ItemType>& the_list)
38     {
39         for (int i = 0; i < the_list.current_length; i++)
40             outs << the_list.item[i] << endl;
41
42         return outs;
43     }
44     //Overloads the << operator so it can be used to output the
45     //contents of the list. The items are output one per line.
46     //Precondition: If outs is a file output stream, then outs has
47     //already been connected to a file.
48     //
49     //Note the implementation of the overloaded << in the header
50     //file! This is commonly done with overloaded friend templates.
51     //Since << is a friend it is NOT a member of the class but
52     //rather in the namespace, this is the simplest implementation
53     //and may make more sense than putting it in genericlist.cpp.
54
55     private:
56     ItemType *item; //pointer to the dynamic array that holds the list.
57     int max_length; //max number of items allowed on the list.
58     int current_length; //number of items currently on the list.
59     };
60     #endif //GENERICLIST_H
```

# DISPLAY 17.5 Program Using the GenericList Class Template (part 1 of 2)

```
1     //Program to demonstrate use of the class template GenericList.
2
3     #include <iostream>
4     #include "genericlist.h"
5     #include "genericlist.cpp"
6     using namespace std;
7     using namespace listsavitch;
8
9     int main( )
10    {
11    GenericList<int> first_list(2);
    first_list.add(1);
    first_list.add(2);
```