In top level of script:

![](bbox=[0.256, 0.143, 0.796, 0.263])

In getAndClear:

![](bbox=[0.312, 0.292, 0.596, 0.382])

FIGURE 7.5: The memory layout from the getAndClear script. The arguments passed into the function become aliases for the objects created at the top level of the script.

as seen outside that function. With a name like getAndClear you could probably figure out that this type of side effect might happen. However, when you pass any mutable value into a function, you need to be aware that the function could change your value, even if you do not really want it to.

How would this be different with a List? Well, the List type is immutable so it would be impossible for the function to change the list. If you wanted it changed, the function would need to return a tuple including both the value gotten and a new List with that value changed. The code below shows how that could be done with some of the methods we have introduced in this chapter.

```
def getAndClear(lst:List[Int],index:Int):(Int,List[Int]) = {
  (lst(index),lst.zipWithIndex.map( tup => {
    val (n,i) = tup
    if(i==index) 0 else n ) } )
}
```

There is only one expression in this function, the tuple to return. The first element in the tuple is lst(index). It looks up the proper value and uses the value there. Remember that looking things up in this way on a List is not really efficient, but we have to do so if given a List and an index. The second part of the tuple is a bit more complex. It called the method zipWithIndex on lst. This returns a new List where each element is a tuple that contains an elements from the List along with the index of that element. We have to do this because we need the index in order to decide if it is the one to be cleared or not. If we were clearing based on value instead of position this would not be needed.

The method map is immediately called on the List of tuples and it is given a function literal that takes one argument called tup, short for tuple. This function literal uses curly