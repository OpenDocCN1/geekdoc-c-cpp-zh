# Chapter 7

# Arrays and Lists in Scala

+   7.1 Making Arrays .................................... 136
+   7.2 Using Arrays ....................................... 137
+   7.3 Lists .............................................. 140
+   7.4 Standard Methods ................................... 143
+     7.4.1 Basic Methods .................................. 143
+     7.4.2 Higher-Order Methods ........................... 146
+     7.4.3 Combinatorial/Iterator Methods ................. 151
+   7.5 A World of Types ................................... 153
+     7.5.1 The Option Type ................................ 154
+     7.5.2 Parametric Functions ........................... 154
+     7.5.3 Subtyping ...................................... 156
+   7.6 Variable Length Argument Lists ..................... 156
+   7.7 Mutability and Aliasing ............................ 159
+   7.8 Basic Argument Passing ............................. 162
+   7.9 Pass-By-Name ....................................... 165
+   7.10 Fill and Tabulate ................................. 167
+   7.11 Complete Grades Script/Software Development ....... 168
+   7.12 End of Chapter Material ........................... 173
+     7.12.1 Problem-Solving Approach ...................... 173
+     7.12.2 Summary of Concepts ........................... 173
+     7.12.3 Self-Directed Study ........................... 174
+     7.12.4 Exercises ..................................... 175
+     7.12.5 Projects ...................................... 177

Adding conditionals and logic expanded our capabilities dramatically. Combining it with recursion gives us the ability to do almost anything we want. Technically, we have full computing power. However, there are some ideas that are challenging to express with what we currently know and there are better ways to say them in Scala and programming languages in general.

One of these ideas is the ability to refer to many different objects. In chapter 3 we gained the ability to refer to objects by names with `val` and `var` declarations. Using those, we could make as many names as we want and hard code in references to them. We could even have big match statements that allow us to select particular variables based on some value. These approaches are verbose and not particularly useful. In this chapter we will begin learning about COLLECTIONS in Scala. Collections are types that allow us to store and look up many different values using a single name. Most of this chapter will focus on the most basic types, ARRAYS and LISTS. They are two different types that on the surface seem to provide similar functionality, but we will see later on that they are actually very different.