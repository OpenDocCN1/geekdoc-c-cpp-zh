The next step is to define a string type variable, called a string object. Defining a string object is similar to defining a variable of a primitive type. For example, the following statement defines a string object named movieTitle.

```
string movieTitle;
```

You can assign a string literal to movieTitle with the assignment operator, like this.

```
movieTitle = "Wheels of Fury";
```

And you can use cout to display the value of the movieTitle object, as shown here.

```
cout << "My favorite movie is " << movieTitle << endl;
```

Program 2-15 is a complete program that demonstrates the preceding statements.

# Program 2-15

```
// This program demonstrates the string class.
#include <iostream>
#include <string> // Required for the string class.
using namespace std;

int main()
{
   string movieTitle;
   movieTitle = "Wheels of Fury";
   cout << "My favorite movie is " << movieTitle << endl;
   return 0;
}
```

# Program Output

My favorite movie is Wheels of Fury

As you can see, working with string objects is similar to working with variables of other types. Throughout this text we will continue to discuss string class features and capabilities.

# Checkpoint

+   2.19 What are the ASCII codes for the following characters? (Refer to Appendix A)
+   C
+   F
+   W

+   2.20 Which of the following is a character literal?
+   'B'
+   "B"