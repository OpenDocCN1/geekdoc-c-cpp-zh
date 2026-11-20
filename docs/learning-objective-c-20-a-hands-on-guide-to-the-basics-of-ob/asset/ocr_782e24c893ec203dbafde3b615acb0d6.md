# # Receiving Objects

So far, reference counting may seem like just a fancy name for “remember to free what you have allocated.” It’s real usefulness becomes apparent when you start passing objects around from one method to another.

An object received from another method is presumed to remain valid for the remainder of the receiving method. In the following example, NSDate’s date method returns an object that represents the current time and date:

```
- (void) doSomethingWithTheCurrentDate
{
    NSDate *currentDate = [NSDate date];

    // currentDate is used, but not stored in an instance variable
    ...
}
```

The method doSomethingWithTheCurrentDate can use currentDate until it returns, without worrying that currentDate will be deallocated.

> **Note** This condition is only true in a single threaded program. In a multithreaded program, it is possible for another thread to deallocate the received object before the receiving method returns. Methods that return objects in a multithreaded environment require special care if you want them to meet this condition. (See the section Multithreading later in this chapter.)

If you want to store a received object in an instance variable and continue to use it after the receiving method returns, you must take an active step to ensure that the object remains valid and is not deallocated. To illustrate this, imagine, as you did in Chapter 6, that you are creating some classes for a rock and roll simulation game. A RockStar object needs a Guitar object:

```
@class Guitar;

@interface RockStar : NSObject
{
    Guitar* guitar;
    ...
}

-(Guitar*) guitar;
-(void) setGuitar:(Guitar*) newGuitar;

...

@end
```