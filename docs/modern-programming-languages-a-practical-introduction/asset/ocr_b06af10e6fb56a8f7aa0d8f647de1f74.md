![](bbox=[0.256, 0.153, 0.755, 0.323])

What becomes of the activation records that are popped off the stack? That depends on the language and the implementation. In many languages, including C, a popped activation record can be deallocated and its memory space can be reused. (As will be shown in Chapter 14, it is possible to implement stack-structured allocation and deallocation very efficiently.)

To drive this idea home let's see one more example. For a little more ML practice, this one will be in ML. Recall the halve function from Chapter 7. It takes a list parameter and returns a pair of lists, each containing half of the elements of the original list.

```
fun halve nil = (nil, nil)
  | halve [a] = ([a], nil)
  | halve (a::b::cs) =
    let
      val (x, y) = halve cs
    in
      (a::x, b::y)
    end
```

Let's trace the operation of this function on the list [1, 2, 3, 4]. In the initial activation, the third alternative for halve is chosen. The variables a, b, and cs are defined by pattern matching. This picture shows the first activation record, just before the function makes its recursive call to halve [3, 4]. The variables x and y do not yet have their values, and the value that the function will return is not yet known.