
mutate the contents. As a result, nothing needs to be returned. The results of this function are held in the modified contents of the array. The following shows this function in action.

```
scala> val numbers=new Array[Int](4)
numbers: Array[Int] = Array(0, 0, 0, 0)

scala> fillArray(numbers,0)
scala> numbers
res3: Array[Int] = Array(2, 3, 4, 5)
```

A new array of integers is created that can hold four values. We call fillArray and enter the values 2, 3, 4, and 5. After doing that we can inspect numbers and see that it now holds those values.

Now we need to perform an operation on the contents of the array. We will skip the step of making a special function for just doing addition or multiplication and jump straight to the more abstract and flexible method where we pass in a function to operate on the contents. In addition to the function doing the operation, we also need an array and an integer for the current index. Unlike what we did in the previous chapter, we do not need to pass in a base case value because we know when we are at the beginning or end of the array. The function could look like this.

```
def operateOnArray(arr:Array[Int],index:Int,func:(Int,Int)=>Int):Int = {
  if(index<arr.length-1) {
    func(arr(index),operateOnArray(arr,index+1,func))
  } else {
    arr(arr.length-1)
  }
}
```

If an index at or beyond the last element of the array is passed in, this function returns the last element of the array. Otherwise, it applies the function to the current element and the result of the recursive function on subsequent elements. We can see this in action on the previously defined array, arr, in these commands.

```
scala> operateOnArray(arr,0,+_)
res0: Int = 30

scala> operateOnArray(arr,0,*_)
res1: Int = 4536
```

Already this allows us to see the added power we get from using an array. Having the values stored gives us the ability to operate on them multiple times without having to input them multiple times.

## 7.3 Lists

Arrays are the built-in collection of choice in most non-functional languages. An array is typically stored as a single block of memory. This makes them fast and efficient for a lot of operations. As we saw though, arrays are mutable. Functional languages tend to lean away from mutation and other side effects. If you do not allow mutation, arrays become much less efficient. If you want to change a single value in the array, you have to make a complete copy of the array. For this reason, functional languages tend to prefer lists. Technically these are linked lists, a data structure that will be discussed later in the book. You do not have to understand the structure in detail to see how to use it.

We can build a list using the same syntax we used to build an array with initial values.

```
scala> List(7,4,6,3,9,1)
res2: List[Int] = List(7, 4, 6, 3, 9, 1)
```

Like the array type, the list type is parametric and Scala will figure out the best type if you use this syntax. There is no syntax for making an uninitialized list. That is because lists are immutable. Once you have created a list, the values in it can not be changed. As such, there is not much point in creating a long list with some default value. Changing it would require making a new list.

However, there is another way to put lists together when we do not know initially all of the values that will be stored in them. We can efficiently build lists one element at a time if we add elements to the front of the list. To add elements to a list we use the "cons" operator, ::. Here is an example of adding a single element to an existing list.

```
scala> val lst=List(2,3,4)
lst: List[Int] = List(2, 3, 4)
```

```
scala> 1::lst
res3: List[Int] = List(1, 2, 3, 4)
```

We begin by creating a list that contains 2, 3, and 4, then cons a 1 to the beginning of the list. This operation did not alter the original list. Instead it gave us a new list with an extra element at the beginning. Because of the way that lists work, this is efficient. It did not actually have to copy the whole list to make it work. We can look at lst again to see that it has not changed.

```
scala> lst
res4: List[Int] = List(2, 3, 4)
```

If you build a list with the cons operator, it is common to start with an empty list. There are two ways to represent an empty list in Scala. One is to use what we did before, but not put any arguments in the parentheses. The other is to use Nil. So we can build the same list we had before this way:

```
scala> 1::2::3::4::Nil
res5: List[Int] = List(1, 2, 3, 4)
```

You have to place the Nil at the end because the :: operator needs to have a list on the right-hand side. Notice that for this to work, the :: operator is right associative. So 1::2::3::Nil is the same as 1::(2::(3::Nil)). This is the opposite of normal mathematical operators, which are left associative. In Scala any operator that ends with a colon will be right associative.

We can use the cons operator to write a function that builds a list of numbers from user input. This is a recursive method that will read in numbers until it gets to "quit". Going until "quit" works well for lists because we can easily and efficiently add new elements to a list. That was not the case for arrays and we needed to have the size of the array set when we began. The method for doing this is quite simple.

```
def inputList():List[Int] = {
  val in = readLine()
  if(in=="quit") Nil else in.toInt::inputList()
}
```

We can see this at work as well if we run it and type in 3, 4, 5, and “quit” on separate lines.

```
scala> inputList()
res6: List[Int] = List(3, 4, 5)
```

It is possible to access the elements of a list the same way you do an array by putting an index inside of parentheses. However, for a list this is very inefficient. The preferred method, especially in a recursive function, is to use the methods head and tail. The head method will give you back the first element of the list. The tail method gives you a list of all the elements after the first element. Using these methods we can write an operateOnList function that mirrors the operateOnArray function like this.

```
def operateOnList(list:List[Int],func:(Int,Int)=>Int) = {
  if(list.tail==Nil) list.head else
  func(list.head,operateOnList(list.tail,func))
}
```

Note that we do not require an index to be passed in. We do not have any +1 or -1 in this function either. That type of behavior comes from the fact that when we recurse, we pass in list.tail. We can see this function in action here.

```
scala> val lst=List(7,4,6,3,9,1)
lst: List[Int] = List(7, 4, 6, 3, 9, 1)
scala> operateOnList(lst,_+_)
res0: Int = 30
```

```
scala> operateOnList(lst,_*_)
res1: Int = 4536
```

This function was written using an if statement. When working with lists, it is also common to use pattern matching. The :: can be used in a pattern to indicate a list with different parts. This particular function can be rewritten as shown here.

```
def operateOnList2(list:List[Int],func:(Int,Int)=>Int):Int = list match {
  case h::Nil => h
  case h::t => func(h,operateOnList2(t,func))
  case _ => 0
}
```

You might wonder about the last case. This is not required, but if we leave it out we will get a warning telling us that the match is not exhaustive. This is not just the compiler being overly picky either. It turns out that the original method that uses an if expression is not completely safe. Try calling it with an empty list and you will see why.

## 7.4 Standard Methods

One of the strengths of Scala is that it has rich interfaces. These are interfaces with a lot of different methods in them. We looked at length and size on the Array and head and tail on the List, but this was only scratching the surface. You can actually call either of those on either Lists or Arrays. However, length and size are not that efficient for Lists while tail is inefficient on the array. In this section we will run through a sampling of the other methods that are available to us when working with Lists and Arrays. We will start with the simple ones.

### 7.4.1 Basic Methods

The methods are broken into a few groups based on what they do. Inside of each group the methods are in alphabetic order. The methods that say they give you a new collection return a collection of the same type that it is called on. So if you call them on an Array you will get back an Array. If you call them on a List you will get back a List. Short examples are shown for each using the lst variable defined above. The type Seq appears occasionally. You can think of this as an Array or a List.

- Methods that give you part of a collection

- drop(n:Int) - Takes an Int and gives you back a new collection with all the elements after skipping that many.

  ```
  scala> drop(2)
  res0: List[Int] = List(6, 3, 9, 1)
  ```

- init - Takes no arguments and returns a new collection with all the elements except the last.

  ```
  scala> lst.init
  res0: List[Int] = List(7, 4, 6, 3, 9)
  ```

- last - Takes no arguments and returns the last element in the collection.

  ```
  scala> lst.last
  res0: Int = 1
  ```

- slice(from:Int, until:Int) - Takes two arguments which are both integer indices. It returns a new collection with all the elements beginning with the index of the first argument and ending with the one before the index of the second value.

  ```
  scala> lst.slice(2,4)
  res0: List[Int] = List(6, 3)
  ```

- splitAt(n:Int) - Takes an Int for the index of the split location. It returns two new collections where the first has the first n elements and the second has the rest.

  ```
  scala> lst.splitAt(3)
  res0: (List[Int], List[Int]) = (List(7, 4, 6),List(3, 9, 1))
  ```
