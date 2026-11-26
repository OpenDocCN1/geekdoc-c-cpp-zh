# # Exercises

+   1. Never throw in a destructor.

+   2. You forgot to make the code exception safe; it is missing a try and catch block.

+   3. Don't allocate in a catch block! Assume that the data allocated within try is lost and continue with damage control.

# # Answers for Lesson 29

# # Quiz

+   1. To use concepts, use #include<concepts> and enable the compiler settings specific to C++20.

+   2. Views are a special case of ranges that feature constant time copy, move, and assignment. All views are ranges, but not all ranges fulfill the criteria for being views.

+   3. Adaptors.

# # Exercises

+   1. It won't compile because DisplayView() has been constrained by the concept ranges::view to accept parameters that are views, as shown below:
+   
+   ```cpp
+   template<ranges::view T>
+   void DisplayView(T& view)
+   {
+       for (auto element : view)
+           cout << element << ' ';
+       cout << endl;
+   }
+   ```

The variable nums is type vector<int>. It is a range, but it is not a view.

+   2. If you want DisplayView() to work with collections/ranges like vector<int>, you need to modify the governing concept accordingly (and change the name, too, perhaps):
+   
+   ```cpp
+   template<ranges::range T>
+   void DisplayRange(T& view)
+   {
+       for (auto element : view)
+           cout << element << ' ';
+       cout << endl;
+   }
+   ```

+   3. The view would combine reverse, transform, and take: