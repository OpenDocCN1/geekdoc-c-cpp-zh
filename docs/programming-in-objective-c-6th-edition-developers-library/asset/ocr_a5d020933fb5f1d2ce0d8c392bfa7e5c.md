```
@interface ClassB : ClassA
-(void) printVar;
@end

@implementation ClassB
-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];

        [b initVar]; // will use inherited method
        [b printVar]; // reveal value of x;

        return 0;
    }
}
```

# Program 8.1 Output

```
x = 100
```

You begin by defining b to be a ClassB object. After allocating and initializing b, you send a message to apply the initVar method to it. But looking back at the definition of ClassB, you’ll notice that you never defined such a method. initVar was defined in ClassA, and because ClassA is the parent of ClassB, ClassB gets to use all of ClassA’s methods. So with respect to ClassB, initVar is an inherited method.

> **Note**
> 
> We briefly mentioned it up to this point, but alloc and init are methods you have used all along that are never defined in your classes. That’s because you took advantage of the fact that they were inherited methods from the NSObject class.

After sending the initVar message to b, you invoke the printVar method to display the value of the instance variable x. The output of x = 100 confirms that printVar was capable of accessing this instance variable. That’s because, as with the initVar method, it was inherited.

Remember that the concept of inheritance works all the way down the chain. So if you define a new class called ClassC, whose parent class is ClassB, like so

```
@interface ClassC: ClassB
...
@end
```

then ClassC inherits all of ClassB’s methods and instance variables, which in turn inherited all of ClassA’s methods and instance variables, which in turn inherited all of NSObject’s methods and