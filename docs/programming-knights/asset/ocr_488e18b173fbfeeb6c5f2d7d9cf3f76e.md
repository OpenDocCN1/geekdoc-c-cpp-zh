When init gets called, notice that the struct gets passed by reference. Thus, the picture, right before init ends is as follows:

![](bbox=[0.25, 0.15, 0.7, 0.29])

After init ends, let's say that the user enters 1. Then we invoke the get_room function. Here is that picture, right before the second line of code in that function:

![](bbox=[0.25, 0.36, 0.78, 0.5])

On this second line of code, get_room calls find_room. The picture after the first line of this function is as follows:

![](bbox=[0.25, 0.58, 0.78, 0.72])

It should be apparent that find_room will return 0 in this instance, to indicate that room 0 is available. Upon its return to get_room, here is the picture:

![](bbox=[0.25, 0.79, 0.78, 0.93])