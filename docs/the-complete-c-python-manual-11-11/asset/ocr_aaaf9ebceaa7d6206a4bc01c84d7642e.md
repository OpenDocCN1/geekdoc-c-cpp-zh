# # C++ COMMENTS

Commenting in C++ involves using a double forward slash '/', or a forward slash and an asterisk, '/*'. You've already seen some brief examples but this is how they work.

# ## STEP 1

Using the Hello World code as an example, you can using the double forward slash on different sections of the code

```
/* My first C++ program
cout << "Hello, world!\n";
```

```
#include <iostream>
using namespace std;

int main()
{
    //My first C++ program
    cout << "Hello, world!\n";
}
```

# ## STEP 4

Be careful when commenting, especially with block asterisk and forward slash comments. It's very easy to forget to add the closing comment block.

```
//helloworld.cpp
//Example illustrating block
//comments and syntax

int main()
{
    //This is my first program
    cout << "Hello, world!\n"; //Outputs 'Hello, world!' from C++

    /* This comment can
    cover several lines
    without the need to add more slashes */
    cout << "This line is now being ignored by the compiler!";
}
```

# ## STEP 2

However, you can also add comments to the end of a line of code, to describe in a better way what's going on:

cout << "Hello, world!\n"; //This line outputs the words 'Hello, world!'. The \n denotes a new line.

Note, you don't have to put a semicolon at the end of a comment. This is because it's a line in the code that's ignored by the compiler.

```
#include <iostream>
using namespace std;

int main()
{
    //My first program
    cout << "Hello, world!\n"; //This line outputs the words 'Hello, world!'. The \n denotes a new line.
}
```

# ## STEP 5

Obviously if you try and build and execute the code if errors out, complaining of a missing curly bracket ? To finish off the block of code. If you've made the error a few times, then it can be time consuming to go back and rectify. Thankfully, the colour coding in Code::Blocks helps identify comments from code.

```
//helloworld.cpp
//Example illustrating block
//comments and syntax

int main()
{
    //This is my first program
    cout << "Hello, world!\n"; //Outputs 'Hello, world!' from C++

    /* This comment can
    cover several lines
    without the need to add more slashes */
    cout << "This line is now being ignored by the compiler!";
}
```

# ## STEP 3

You can comment out several lines by using the forward slash and asterisk:

/* This comment can
cover several lines
without the need to add more slashes */

Just remember to finish the block comment with the opposite asterisk and forward slash.

```
/* This comment can
cover several lines
without the need to add more slashes */
```

```
int main()
{
    //My first C++ program
    cout << "Hello, world!\n";
    cout << "And greetings from C++";

    /* This comment can
    cover several lines
    without the need to add more slashes */
}
```

# ## STEP 6

If you're using block comments, it's good practise in C++ to add an asterisk to each new line of the comment block. This also helps you to remember to close the comment block off before continuing with the code:

```
/* This comment can
cover several lines
* without the need to add more slashes */
```

```
int main()
{
    //My first C++ program
    cout << "Hello, world!\n";
    cout << "And greetings from C++";

    /* This comment can
    cover several lines
    * without the need to add more slashes */
    cout << "This line is now being ignored by the compiler!";
}
```