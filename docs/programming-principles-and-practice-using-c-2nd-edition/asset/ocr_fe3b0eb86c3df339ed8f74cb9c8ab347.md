+   - Retrieve data items
+     - By index (e.g., the 42nd element)
+     - By value (e.g., the first record with the “age field” 7)
+     - By properties (e.g., all records with the “temperature field” >32 and <100)
+   - Modify a container
+     - Add data
+     - Remove data
+     - Sort (according to some criteria)
+   - Perform simple numeric operations (e.g., multiply all elements by 1.7)

We’d like to do these things without getting sucked into a swamp of details about differences among containers, differences in ways of accessing elements, and differences among element types. If we can do that, we’ll have come a long way toward our goal of simple and efficient use of large amounts of data.

Looking back at the programming tools and techniques from the previous chapters, we note that we can (already) write programs that are similar independently of the data type used:

+   - Using an int isn’t all that different from using a double.
+   - Using a vector<int> isn’t all that different from using a vector<string>.
+   - Using an array of double isn’t all that different from using a vector<double>.

We’d like to organize our code so that we have to write new code only when we want to do something really new and different. In particular, we’d like to provide code for common programming tasks so that we don’t have to rewrite our solution each time we find a new way of storing the data or find a slightly different way of interpreting the data.

+   - Finding a value in a vector isn’t all that different from finding a value in an array.
+   - Looking for a string ignoring case isn’t all that different from looking at a string considering uppercase letters different from lowercase ones.
+   - Graphing experimental data with exact values isn’t all that different from graphing data with rounded values.
+   - Copying a file isn’t all that different from copying a vector.

We want to build on these observations to write code that’s

+   - Easy to read
+   - Easy to modify