```
scala> lst.map(*2)
res0: List[Int] = List(14, 8, 12, 6, 18, 2)
```

+   • partition(p: (A)=>Boolean) - Takes a function that will operate on an element and return a Boolean. Returns a tuple with two new collections. The first contains only the elements for which the function is true and the second is the rest.

```
scala> lst.partition(_<5)
res0: (List[Int], List[Int]) = (List(4, 3, 1),List(7, 6, 9))
```

+   • takeWhile(p: (A)=>Boolean) - Takes a function that will operate on an element and return a Boolean. Returns a new collection that contains all elements all the elements at the beginning for which that function is true.

```
scala> lst.takeWhile(_>3)
res0: List[Int] = List(7, 4, 6)
```

While the first set of methods was straightforward, this group could use a bit more explanation. We will focus on map and filter because they are very standard in the functional programming world. Imagine we have a list or an array of people's names. This list might be very long, but for our sample code we will use just a few so you can see the illustration. The names are in the normal format that people write them: "first middle last" with the middle name being optional or potentially having multiple middle names. For programming purposes we would like them to be in the format "last, first middle" because we often care more about the last name. What we have described here is the application of a function to every element of a sequence to get back a new sequence with the modified elements. That is exactly what the map method does for us. All we have to do is figure out how we would write a function to do that transformation and then we can use it with map. The transformation we want to do is to take the last word in the name and move it to the front with a comma and a space between it and the first name. Basically, we want to split up the string on the last space. The methods listed above could do this nicely, if only they worked on a String. As it turns out, they do. We can use a String as a sequence of characters. So we can use lastIndexOf to find the last space and splitAt to make two Strings. We can see this on a particular string here.

```
scala> val name="Mark C. Lewis"
name: java.lang.String = Mark C. Lewis
scala> name.splitAt(name.lastIndexOf(' ')+1)
res45: (String, String) = (Mark C. ,Lewis)
```

Now all we need to do is put that back together in the opposite order with a comma and a space.

If we were going to be reorganizing names like this frequently, we could put this code in a stand-alone function. If not, we can use a function literal to define it on the fly. For this example, we will use the latter approach.

```
scala> val names=List("Mark C. Lewis","Jason C. Hughes",
"Glen R. Stewart","Jen Hogan")
names: List[java.lang.String] = List(Mark C. Lewis, Jason C. Hughes,
Glen R. Stewart, Jen Hogan)
```

```
scala> val lnames=names.map(n => {
```