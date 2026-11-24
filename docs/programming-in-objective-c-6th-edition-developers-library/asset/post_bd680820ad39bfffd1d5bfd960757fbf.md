
Program 15.7 sets up an array to store the names of the months of the year and then prints them.

## Program 15.7

Click here to view code image

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int i;
    @autoreleasepool {
        // Create an array to contain the month names

        NSArray *monthNames = [NSArray arrayWithObjects:
                               @"January", @"February", @"March", @"April",
                               @"May", @"June", @"July", @"August", @"September",
                               @"October", @"November", @"December", nil];

        // Now list all the elements in the array

        NSLog (@"Month Name");
        NSLog (@"==== ====");

        for (i = 0; i < 12; ++i)
            NSLog (@" %2i %@", i + 1, [monthNames objectAtIndex: i]);
    }
    return 0;
}
```

### Program 15.7 Output

| Month | Name |
|-------|------|
| 1 | January |
| 2 | February |
| 3 | March |
| 4 | April |
| 5 | May |
| 6 | June |
| 7 | July |
| 8 | August |
| 9 | September |
| 10 | October |
| 11 | November |
| 12 | December |

You can use the class method arrayWithObjects: to create an array with a list of objects as its elements. In such a case, the objects are listed in order and are separated by commas. This is a special syntax used by methods that can take a variable number of arguments. To mark the end of the list, nil must be specified as the last value in the list; it is not actually stored inside the array.

Program 15.7 monthNames is set to the 12 string values specified by the arguments to arrayWithObjects:.

Elements are identified in an array by their index numbers. Similar to `NSString` objects, indexing begins with zero. So, an array containing 12 elements has valid index numbers 0–11. To retrieve an element of an array using its index number, you use the `objectAtIndex:` method.

The program simply executes a `for` loop to extract each element from the array using the `objectAtIndex:` method. Each retrieved element is displayed with `NSLog`.

Objective-C enables you to easily set up an `NSArray` of objects using the following syntax:

```
@[elem1, elem2, ... elemn]
```

In this case, you do not put `nil` at the end of the list of elements.

Objective-C allows you to reference array elements using this syntax:

```
array[index]
```

Which is equivalent to writing the following expression:

```
[array objectAtIndex: index]
```

You can also store a reference to an object inside an array using this syntax:

```
array[index] = object
```

which is the same as writing this:

![](img/5c938370611bc26a999128688b854a97_324_0.png)

```
[array setObject: object forIndex: index]
```

Program 15.8 is a rewrite of Program 15.7 illustrating the alternate syntax for defining arrays and referencing elements.

## Program 15.8

Click here to view code image

![](img/5c938370611bc26a999128688b854a97_324_1.png)

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    int  i;

    @autoreleasepool {
        // Create an array to contain the month names

        NSArray *monthNames = @[@"January", @"February", @"March", @"April",
                                @"May", @"June", @"July", @"August", @"September",
                                @"October", @"November", @"December"];

        // Now list all the elements in the array

        NSLog (@"Month  Name");
        NSLog (@"=====  =====");

        for (i = 0;  i < 12;  ++i)
            NSLog (@" %2i    %@",
                   i + 1, monthNames[i]);
    }

    return 0;
}
```

## Program 15.9

Click here to view code image

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *numbers = [NSMutableArray array];
        int i;

        // Create an array with the numbers 0-9
        for (i = 0; i < 10; ++i )
            numbers[i] = @(i);

        // Sequence through the array and display the values
        for (i = 0; i < 10; ++i )
            NSLog (@"%@", numbers[i]);

        // Look how NSLog can display it with a single %@ format
        NSLog (@"===== Using a single NSLog");
        NSLog (@"%@", numbers);
    }
    return 0;
}
```

### Program 15.9 Output

Click here to view code image

```
2013-11-12 15:25:42.701 prog15.7[6379:903] 0
2013-11-12 15:25:42.704 prog15.7[6379:903] 1
2013-11-12 15:25:42.704 prog15.7[6379:903] 2
2013-11-12 15:25:42.704 prog15.7[6379:903] 3
2013-11-12 15:25:42.705 prog15.7[6379:903] 4
2013-11-12 15:25:42.705 prog15.7[6379:903] 5
2013-11-12 15:25:42.705 prog15.7[6379:903] 6
2013-11-12 15:25:42.706 prog15.7[6379:903] 7
2013-11-12 15:25:42.706 prog15.7[6379:903] 8
2013-11-12 15:25:42.706 prog15.7[6379:903] 9
2013-11-12 15:25:42.707 prog15.7[6379:903] ===== Using a single NSLog
2013-11-12 15:25:42.707 prog15.7[6379:903] (
    0,
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8,
    9
)
```

(Here we left in all NSLog output just to distinguish the difference in appearance between the first and second sets of output.)

The NSMutableArray method array simply creates an empty mutable array object for you. The number of elements in the array is not specified and the array can grow as large as you like.

Recall that you cannot store a basic data type like an integer into a collection such as an array. So, we make an NSNumber object out of each value of i, which ranged from 0 through 9.

If you want to add an object to the end of an array, you can use the addObject: method. So, in Program 15.9, we could have written

```
[numbers addObject: @(i)];
```

to add each NSNumber object that is created, in turn, to the end of the array numbers.

The program then enters a for loop to display each of the number objects stored in the array.

Finally, in Program 15.9, you see how a single %@ can be used in NSLog's format string to display the entire numbers array at once.

### Note

How does NSLog know how to display the objects stored in the array? For each element in the array, NSLog uses the description method from the class the element belongs to. If it is the default method inherited from NSObject, you just get the object's class and address, as previously noted. In this case, however, you get a meaningful display, indicating that a customized description method has been implemented in the NSNumber class.

The Foundation classes for working with arrays provide many conveniences. However, in the case of manipulating large arrays of numbers with complex algorithms, learning how to perform such a task using the lower-level array constructs provided by the underlying C language might be more efficient, in terms of both memory usage and execution speed. Refer to the section titled “Arrays” in Chapter 13 for more information.

## Making an Address Book

Let’s take a look at an example that starts to combine a lot of what you have learned to this point by creating an address book.2 Your address book will contain address cards. For the sake of simplicity, your address cards will contain only a person’s name and email address. Extending this concept to other information, such as address and phone number, is straightforward, but we leave that as an exercise for you at the end of this chapter.

2 OS X and iOS provide an entire Address Book framework that offers extremely powerful capabilities for working with address books.

The two classes we create, an AddressBook and AddressCard class, and the relationship between the two are depicted in Figure 15.5.

![](img/5c938370611bc26a999128688b854a97_327_0.png)

Figure 15.5 An AddressBook that contains AddressCards

## Creating an Address Card

We start by defining the AddressCard class. You want the capability to create a new address card, set its name and email fields, retrieve those fields, and print the card. In a graphics environment, you could use some handy methods to draw your card on your computer's screen or iOS device's window. But here you stick to a simple Console interface to display your address cards.

Program 15.8 shows the interface file for your new AddressCard class. We're not going to synthesize the accessor methods yet; writing them yourself offers valuable lessons.

### Program 15.10 Interface File AddressCard.h

Click here to view code image

```
#import <Foundation/Foundation.h>

@interface AddressCard: NSObject

- (void) setName: (NSString *) theName;
- (void) setEmail: (NSString *) theEmail;
- (NSString *) name;
- (NSString *) email;

- (void) print;

@end
```

This is straightforward, as is the implementation file in Program 15.10.

### Program 15.10 Implementation File AddressCard.m

Click here to view code image
