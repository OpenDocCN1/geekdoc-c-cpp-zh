![](bbox=[0.26, 0.09, 0.73, 0.3])

FIGURE 7.4: What the memory looks like after the introduction of l2 and a2.

# 7.8 Basic Argument Passing

Now that we have looked at the way memory is organized for variable declarations and the aliasing issue, we should take another look at what happens when you call a function. The two are actually very similar. When you pass values into a function, the function has local vals with the local argument names, but they reference the same objects that the outside variables referenced. Consider the following code from a script.

```
def getAndClear(arr:Array[Int],index:Int):Int = {
  val ret=arr(index)
  arr(index)=0
  ret
}

val numbers=Array(7,4,9,8,5,3,2,6,1)
val place=5
val value=getAndClear(numbers,place)
// Other stuff
```

The function is passed an Array of Ints and an index for a location in that array. It is supposed to return the value at that location and also "clear" that location. The meaning of "clear" here is to store a zero at that location. To see how this works look at figure 7.5 which shows the arrangement of memory. The function is defined and the variables numbers and place are both declared and initialized. We get new objects for them to reference.

When the getAndClear function is called, numbers and place are passed in to be the values of the arguments arr and index. While the code is in getAndClear, arr is an alias for the object referred to by numbers and index is an alias for the object referred to by place. This is significant because the getAndClear method has a side effect. It modifies one of the values stored in the Array that is passed to it, when the code gets to "Other stuff", the memory looks a bit different as shown in figure 7.6. At that point, the function has finished so its local variables are no longer needed. In addition, the 6th element in the array numbers has been changed. The function managed to change the value for the Array