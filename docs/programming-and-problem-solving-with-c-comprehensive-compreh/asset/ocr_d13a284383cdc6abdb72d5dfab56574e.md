the item for which we are searching; at worst, we eliminate half of the remaining list from consideration.

![](bbox=[0.17, 0.15, 0.83, 0.36])

We need to keep track of the first possible place to look (**first**) and the last possible place to look (**last**). At any one time, we are looking only in **data[first]** through **data[last]**. When the function begins, **first** is set to 0 and **last** is set to **length**-1 to encompass the entire list.

Our three previous search algorithms have been Boolean observer operations. They just answer a simple question: Is this item in the list? Let's code the binary search as a void function that not only asks whether the item is in the list, but also asks which one it is (if the item is there). To do so, we need to add two parameters to the parameter list: a Boolean flag **found** (to tell us whether the item is in the list) and an integer variable **position** (to tell us which item it is). If **found** is false, **position** is undefined.