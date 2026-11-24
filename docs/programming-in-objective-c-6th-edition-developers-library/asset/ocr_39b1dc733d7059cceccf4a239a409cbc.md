However, to do that, you need to learn how to write a special copying method. We revisit this topic in Chapter 18, “Copying Objects.”

Before leaving this section, let’s think about the getter side of the `Rectangle` class. Suppose in your test program from Program 8.4 you inserted the following lines after you had set your `Rectangle`’s values:

Click here to view code image

```
XYPoint *theOrigin = myRect.origin;

theOrigin.x = 200;
theOrigin.y = 300;
```

What do you think would happen to the `myRect`’s origin after this code was executed? Right, its origin would be changed to (200, 300). The origin object that the getter returns is “vulnerable.” Anyone changing its x or y value changes the rectangle’s x or y value accordingly. For this reason, the safest way to write a getter that returns an object is to actually make a copy of the object and to return that copy. In that way, you are protecting the instance variable from inadvertently getting changed. We won’t make that change here, but leave that as an exercise for you. Note that you face a performance penalty if you copy your objects before returning them. You’ll have to judge if that tradeoff is worth it when designing your class.

# Overriding Methods

We noted earlier in this chapter that you can’t remove or subtract methods through inheritance. However, you can change the definition of an inherited method by overriding it.

Returning to your two classes, `ClassA` and `ClassB`, assume that you want to write your own `initVar` method for `ClassB`. You already know that `ClassB` will inherit the `initVar` method defined in `ClassA`, but can you make a new method with the same name to replace the inherited method? The answer is yes, and you do so simply by defining a new method with the same name. A method defined with the same name as that of a parent class replaces, or overrides, the inherited definition. Your new method must have the same return type and take the same number and type of arguments as the method you are overriding.

Program 8.6 shows a simple example to illustrate this concept.

# Program 8.6

Click here to view code image

```
// Overriding Methods

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
}

-(void) initVar;
```