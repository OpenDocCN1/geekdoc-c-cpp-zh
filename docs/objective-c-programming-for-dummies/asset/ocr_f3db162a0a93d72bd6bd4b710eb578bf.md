Take a look at an example now. In the Vacation project's `main.m`, you create a string object and then pass that as an argument into the `init` method when you create the destination object, as shown here:

```
NSString * englandText = [[NSString alloc]
    initWithFormat:@"%@", @"England"];
Destination * england = [[Destination alloc]
    initWithCountry:englandText andBudget:2000.00
    withExchangeRate:1.50];
```

I explain why I need to create the `englandText` by using `alloc` and `init` later in this section, as I promised to do in Chapter 11.

The `Destination` object remains around until the program is terminated. At that point, everything gets deallocated, so no problem and no real (although some potential) memory management issues exist.

But what happens if I decide sometime along the way on my trip not to go to England after all. I really have always wanted to go to Antarctica, and an opportunity to hitch a ride on a rock star's private jet presents itself, so bye-bye England, and hello Ushuaia, Tierra del Fuego, Argentina.

Before I take off, however, I want to do one thing, besides send for my long underwear, which I left safely packed away at a friend's house in Minneapolis. I need to delete England as a destination, freeing that budget money, and create a new destination — Antarctica.

As I said earlier, when you are doing memory management, it is your responsibility to keep Cocoa informed about your usage of objects, so if you don't need an object any longer, you send it a `release` message:

```
{england release};
```

release does not deallocate the object!

Let me say that again — release does not deallocate the object!

All `release` does is decrement the retain count by 1. This is very important to keep in mind because although one method or object in your application may no longer need an object, it still may be needed by another method or object in your program. That's why you don't `dealloc` it yourself, trusting Cocoa to manage the retain count for you. But it is your job (and I repeat myself a lot here to make sure that you understand this) to keep Cocoa informed of your object by using the `release` message.

Well that's cool, and being a good citizen, the `england` object wants to release all its objects in its `dealloc` method. No problem here, one would think. `Destination` has instance variables pointing to the objects it uses:

![](bbox=[0.04, 0.65, 0.12, 0.75])