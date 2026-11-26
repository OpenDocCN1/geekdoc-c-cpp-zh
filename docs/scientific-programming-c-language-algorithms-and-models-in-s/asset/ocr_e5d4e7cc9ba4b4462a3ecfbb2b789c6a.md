# Hands on 15.4 - Quicksort

![](bbox=[0.105, 0.172, 0.285, 0.232])

Write a data ordering program using the Quicksort algorithm with a recursive function. For simplicity, set \(N_{min} = 1\). Use it for a value of \(N\) for which the Insertion sort algorithm took a long time. Does something change if \(N_{min} = 2\)?

# 15.3.3 Representations of a recursive process

Let us recall how a computer manages recursive calls of a single function. When a recursive function, let us call it `quicksort` to be more specific, calls `quicksort` itself, the status of all variables declared in the first `quicksort` are saved in memory in a special structure called `stack` (defined in Chapter 17). Although the second function `quicksort` uses variables with the same name, the variables declared in the first function are not overwritten. In this way, when the program exits the second `quicksort` and returns to the first function, the variables of the latter are read from the stack and the execution of the first `quicksort` resumes from where it was left off.

The execution of a recursive function like `quicksort` can be efficiently represented by imagining each function to be a Chinese box containing another two boxes of smaller sizes. Only the boxes of the smallest size do not contain any other box. Initially, all boxes are closed. Each time a box is opened, a number of rice grains equal to the number of variables that is declared in that function is placed inside it (but outside of the boxes it might contain and which are surely still closed). Next, we proceed to open the first one of the boxes it contains (a recursive call) and we repeat the same operations described above. Only when reaching a box of the smallest size, which is always empty, it is opened and closed immediately afterwards. Each time a box is closed, it is sealed and not touch any more. The non-empty boxes are closed (and sealed) only when all the boxes it contains are sealed. Just before closing a box, we remove the rice grains from it.

In this analogy the number of open boxes represent the number of active recursive functions, i.e., the number of made calls whose execution has not yet ended. Moreover, the number of rice grains in the boxes correspond to the number of variables that have been stored in the stack.