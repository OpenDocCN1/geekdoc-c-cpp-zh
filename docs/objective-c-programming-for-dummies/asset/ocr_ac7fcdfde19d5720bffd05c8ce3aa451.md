Note: You are still working in the main.m file. If you need to, scroll down to find the main function. It should look like the following:

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {

    return 0;
}
```

# Coding the functionality in the main function

I now take you through coding the main function. I break this down into a series of steps:

+   1. Declaring the local variables
+   2. Instantiating an object
+   3. Sending messages to your objects
+   4. Adding the code for England

# Declaring the local variables

The first thing you do in your program is to declare some local variables, just as you did in Chapter 5.

Type the following lines of code into main after the first brace and before the return 0; statement:

```
double numberDollarsInEuroland = 100;
double numberEuros = 100;
double numberDollarsInPoundland = 100;
double numberPounds = 100;
```

![](bbox=[0.11, 0.76, 0.21, 0.85])

Xcode displays a warning indicator — a yellow triangle — to the left of the lines you just entered and also in the Activity viewer. Don’t panic! Xcode is letting you know that these variables are being initialized but Xcode hasn’t seen them get used — yet. These warnings vanish after you enter more code later in this section.

# Instantiating an object

The next thing you do is instantiate an object.