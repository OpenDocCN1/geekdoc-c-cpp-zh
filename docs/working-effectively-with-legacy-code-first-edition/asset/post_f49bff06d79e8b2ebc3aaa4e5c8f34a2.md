
```
colors(colors), selection(selection)
{}
void draw();
};
void Renderer::draw()
{
for(vector<point>::iterator it = renderingRoots.begin();
it != renderingRoots.end();
++it)
{
point p = *it;
...
pointRenderer->drawPoint(p.x,p.y,colors[n]);
}
...
}
```

Figure 25.1 shows what it looks like in UML.

![](img/2c3232c7e7bbc3c19011dd22ad42a873_356_0.png)

Figure 25.1 GDIBrush after Break Out Method Object.

Our ending point is a little odd. We have a class (GDIBrush) that implements a new interface (PointRenderer), and the only use of that interface is by an object (a Renderer) that is created by the class. You might have a sick feeling in the pit of your stomach because we’ve made details that were private in the original class public so that we could use this technique. Now the drawPoint method that was private in GDIBrush is exposed to the world. The important thing to notice is that this isn’t really the end.

Over time, you'll grow disgusted with the fact that you can't instantiate the original class in test harness, and you will break dependencies so that you can. Then you'll look at other options. For instance, does PointRenderer need to be an interface? Can it be a class that holds a GDIBrush? If it can, maybe you can start to move to a design based on this new concept of Renderers. That is only one of the simple refactorings we may be able to do when we get the class under test. The resulting structure might invite many more.

Break Out Method Object has several variations. In the simplest case, the original method doesn't use any instance variables or methods from the original class. We don't need to pass it a reference to the original class.

In other cases, the method only uses data from the original class. At times, it makes sense to put this data into a new data-holding class and pass it as an argument to the method object.

The case that I show in this section is the worst case; we need to use methods on the original class, so we use Extract Interface (362) and start to build up some abstraction between the method object and the original class.

## Steps

- 1. Create a class that will house the method code.
- 2. Create a constructor for the class and Preserve Signatures (312) to give it an exact copy of the arguments used by the method. If the method uses an instance data or methods from the original class, add a reference to the original class as the first argument to the constructor.
- 3. For each argument in the constructor, declare an instance variable and give it exactly the same type as the variable. Preserve Signatures (312) by copying all the arguments directly into the class and formatting them as instance variable declarations. Assign all of the arguments to the instance variables in the constructor.
- 4. Create an empty executor method on the new class. Often this method is called run(). We used the name draw in the example.
- 5. Copy the body of the old method into the execution method and compile to Lean on the Compiler (315).
- 6. The error messages from the compiler should indicate where the method is still using methods or variables from the old class. In each of these cases, do what it takes to get the method to compile. In some cases, this is as simple as changing a call to use the reference to the original class. In other cases, you might have to make methods public on the original class or introduce getters so that you don’t have to make instance variables public.
- 7. After the new class compiles, go back to the original method and change it so that it creates an instance of the new class and delegates its work to it.
- 8. If needed, use Extract Interface (362) to break the dependency on the original class.

## Definition Completion

In some languages, we can declare a type in one place and define it in another. The languages in which this capability is most apparent are C and C++. In both of them, we can declare a function or method in one place and define it someplace else, usually in an implementation file. When we have this capability, we can use it to break dependencies.

Here is an example:

```cpp
class ClateBindingDispatchDriver : public CDispatchDriver
{
public:
    ClateBindingDispatchDriver ();
    ~ClateBindingDispatchDriver ();

    ROOTID GetROOTID (int id) const;
    void BindName (int id,
                   OLECHAR FAR *name);
    ...

private:
    CArray<ROOTID, ROOTID&> rootsIds;
};
```

This is the declaration of a little class in a C++ application. Users create ClateBindingDispatchDrivers and then use the BindName method to associate names with IDs. We want to provide a different way of binding names when we use this class in a test. In C++, we can do this using Definition Completion. The BindName method was declared in the class header file. How can we give it a different definition under test? We include the header containing this class declaration in the test file and provide alternate definitions for the methods before our tests.

```cpp
#include "LateBindingDispatchDriver.h"

ClateBindingDispatchDriver::ClateBindingDispatchDriver() {}
ClateBindingDispatchDriver::~ClateBindingDispatchDriver() {}

ROOTID GetROOTID (int id) const { return ROOTID(-1); }

void BindName(int id, OLECHAR FAR *name) {}

TEST(AddOrder, BOMTreeCtrl)
{
    ClateBindingDispatchDriver driver;
    CBMTreeCtrl ctrl(driver);

    ctrl.AddOrder(OrderFactory::makeDefault());
    LONGS_EQUAL(1, ctrl.OrderCount());
}
```

When we define these methods directly in the test file, we are providing the definitions that will be used in the test. We can provide null bodies for methods that we don't care about or put in sensing methods that can be used across all of our tests.

When we use Definition Completion in C or C++, we are pretty much obligated to create a separate executable for tests that use the completed definitions. If we don't, they will clash with the real definitions at link time. One other downside is that we now have two different sets of definitions for the methods of a class, one in a test source file and another in a production source file. This can be a big maintenance burden. It can also confuse debuggers if we don't set up the environment correctly. For these reasons, I don't recommend using Definition Completion except in the worst dependency situations. Even then, I recommend doing it just to break initial dependencies. Afterwards, you should bring the class under test quickly so that the duplicate definitions can be removed.

## Steps

- 1. Identify a class with definitions you'd like to replace.
- 2. Verify that the method definitions are in a source file, not a header.
- 3. Include the header in the test source file of the class you are testing.
- 4. Verify that the source files for the class are not part of the build.
- 5. Build to find missing methods.
- 6. Add method definitions to the test source file until you have a complete build.

## Encapsulate Global References

When you are trying to test code that has problematic dependencies on globals, you essentially have three choices. You can try to make the globals act differently under test, you can link to different globals, or you can encapsulate the globals so that you can decouple things further. The last option is called _Encapsulate Global References_. Here is an example in C++:

```cpp
bool AGG230_active_frame[AGG230_SIZE];
bool AGG230_suspended_frame[AGG230_SIZE];

void AGGController::suspend_frame()
{
    frame.copy(AGG230_suspended_frame,
               AGG230_active_frame);
    clear(AGG230_active_frame);
    flush_frame_buffers();
}

void AGGController::flush_frame_buffers()
{
    for (int n = 0; n < AGG230_SIZE; ++n) {
        AGG230_active_frame[n] = false;
        AGG230_suspended_frame[n] = false;
    }
}
```

In this example, we have some code that does work with a few global arrays. The suspend_frame method needs to access the active and suspended frames. At first glance, it looks like we can make the frames members of the AGGController class, but some other classes (not shown) use the frames. What can we do?

One immediate thought is that we can pass them as parameters to the suspend_frame method using _Parameterize Method_ (383), but after we do that, we'll have to pass them as parameters to any methods that suspend_frame calls that use them as globals. In this case, flush_frame_buffers is an offender.

The next option is to pass both frames as constructor arguments to AGGController. We could do that, but it is worth taking a look at other places where they are used. If it seems that whenever we use one we are also using the other, we could bundle them together.

> If several globals are always used or are modified near each other, they belong in the same class.

The best way to handle this situation is to look at the data, the active and suspended frames, and think about whether we can come up with a good name
