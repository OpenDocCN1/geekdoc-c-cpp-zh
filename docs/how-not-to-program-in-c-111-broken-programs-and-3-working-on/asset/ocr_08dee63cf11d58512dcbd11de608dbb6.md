```
40     array(const array &old_array)
41     {
42         delete []data;
43         data = new int[old_array.size];
44
45         memcpy(data, old_array.data,
46                 size * sizeof(data[0]));
47     }
48     // operator =.
49     // Delete the old data and copy
50     array & operator = (
51             const array &old_array)
52     {
53         delete []data;
54         data = new int[old_array.size];
55
56         memcpy(data, old_array.data,
57                 size * sizeof(data[0]));
58         return (*this);
59     }
60     public:
61     // Get a reference to an item in the array
62     int &operator [](const unsigned int item)
63     {
64         return data[item];
65     }
66 };
67
68 /**********************************************************************
69  * three_more_elements --
70  *      Copy from_array to to_array and
71  *      put on three more elements.
72 ************************************************************************/
73 void three_more_elements(
74     // Original array
75     array to_array,
76
77     // New array with modifications
78     const array &from_array
79 )
80 {
81     to_array = from_array;
82     to_array[10] = 1;
83     to_array[11] = 3;
84     to_array[11] = 5;
85 }
86 int main()
87 {
```