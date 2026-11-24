two
three
four
dataArray2:
three
four

The program defines the mutable array object dataArray and sets its elements to the string objects @"one", @"two", @"three", and @"four". As we've discussed, the assignment

```
dataArray2 = dataArray;
```

simply creates another reference to the same array object in memory. When you remove the first object from dataArray2 and subsequently print the elements from both array objects, it's no surprise that the first element (the string @"one") is gone from both array object references.

Next, you create a mutable copy of dataArray and assign the resulting copy to dataArray2. This creates two distinct mutable arrays in memory, both containing three elements. Now when you remove the first element from dataArray2, it has no effect on the contents of dataArray, as verified by the last output for dataArray.

Note that making a mutable copy of an object does not require that the object being copied be mutable. The same applies to immutable copies: You can make an immutable copy of a mutable object.

# Shallow Versus Deep Copying

Program 18.1 fills the elements of dataArray with immutable strings. (Recall that constant string objects are immutable.) In Program 18.2, you fill it with mutable strings instead so that you can change one of the strings in the array. Take a look at Program 18.2 and see whether you understand its output.

# Program 18.2

Click here to view code image

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSMutableArray *dataArray = [NSMutableArray arrayWithObjects:
                                     [NSMutableString stringWithString: @"one"],
                                     [NSMutableString stringWithString: @"two"],
                                     [NSMutableString stringWithString: @"three"],
                                     nil
                                     ];
        NSMutableArray *dataArray2;
        NSMutableString *mStr;

        NSLog (@"dataArray: ");
        for ( NSString *elem in dataArray )
            NSLog (@" %@", elem);

        // make a copy, then change one of the strings
```