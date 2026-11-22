**Figure 10.2:**
The properties of our new TDate component in the Object Inspector

![](bbox=[0.65, 0.123, 0.9, 0.27])

Besides trying to build your own sample application using this component (something I really suggest you do), you can now open the DateComponent application project, which is an updated version of the component we've built step-by-step over the last few sections of this chapter. This is basically a simplified version of the DateEvent application project, because now the event handler is directly available in the Object Inspector.

**note** If you open the DateCompTest application project before compiling and installing the specific component package (DatePackage application project), the IDE won't recognize the component as it opens the form and will give you an error message. You won't be able to compile the program or make it work properly until you install the new component.

# Implementing Enumeration Support in a Class

In Chapter 3 we have seen how you can use a for-in loop as an alternative to a classic for loop. In that section I described how you can use for-in loops for arrays, strings, sets and some other system data types. It is possible to apply such a loop to any class, as long as it defines enumeration support. While the most obvious example will be classes that contain lists of elements, from a technical point of view this feature is quite open ended.

There are two rules you have to follow to support enumerating the elements of a class in Object Pascal: add a method call GetEnumerator that returns a class (the actual enumerating class); define this enumerating class with a next method and a Current property, the first for navigating among elements and the second for