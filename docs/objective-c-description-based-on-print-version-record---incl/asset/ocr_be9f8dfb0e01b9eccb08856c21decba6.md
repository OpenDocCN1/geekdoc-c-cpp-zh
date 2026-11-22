# # Accessing Array Elements

You created an array in the previous task. Now how do you access individual elements in that array? For example, what if you want to access the element at array[0]?

To do that, you send the array an objectAtIndex: message along with the index value you want to access:

```
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
        initWithObjects: @"red", @"white",
        @"blue", nil];

    printf("array[0] = %s", [[array
        objectAtIndex: 0] cString]);
}
```

In this task, you'll see how to access individual elements with the objectAtIndex: message.

# ## To access individual elements:

+   1. Create a program named accesselements.m.
+   2. In accesselements.m, enter the code shown in Listing 9.3. This code creates the array and initializes it with data.
+   3. Add the code to access the elements of your choice with the objectAtIndex: message and turn the Objective-C string into a C-style string before passing it to the printf() function (Listing 9.4).
+   4. Save accesselements.m.
+   5. Run the accesselements.m program. You should see the following: array[0] = red.

```
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
        initWithObjects: @"red", @"white",
        @"blue", nil];
    .
    .
    .
    return 0;
}
```

Listing 9.3 Starting accesselements.m.

```
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
        initWithObjects: @"red", @"white",
        @"blue", nil];

    printf("array[0] = %s", [[array
        objectAtIndex: 0] cString]);

    return 0;
}
```

Listing 9.4 The accesselements.m program.

# ### Tip

To insert an object into an array, you use the insertObject:atIndex: message.