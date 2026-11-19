you should take a second to think about how you sort things as a human. There are some different scenarios you could consider. When you were younger, odds are that you were given assignments in school where you had to sort a list of words into alphabetical order. What approach did take to doing that? Could you write a step-by-step procedure to explain to a small child who was doing it for the first time how he/she might go about it?

The procedure that you use might vary depending on what you have to work with. In the list of words, you might need to write it down as a sorted list and you do not want to have to erase and move things around if at all possible. You might be sorting folders in a filing cabinet. The folders can slide backward and forward. They do not have any set position, and moving a folder is not all that hard to do. On the other hand, imagine the silly situation of having to sort cars in a parking lot by their license plates. The cars do not move easily. Each move takes effort and they certainly do not slide around.

Take some time to consider how you would sort in these different scenarios. How does the type of object impact your approach? Space can also be an issue. If you are sorting folders in a big room you might pick a different approach than if you are in a small closet with a file cabinet. For the cars, you might pick one approach if you are moving the cars from one long row to a completely different row than you would if there was only one open space for you to park cars in as you move things around.

The sorts that we are going to work with here not only work with a basic comparison operation, they are also intended to work with arrays and can work IN-PLACE. This implies that they can be done using just a single array. You do not have to make a copy. Not all sorts have this property. So this is like the parking lot with only a few open spaces.

# 13.1.1 Bubble Sort

The first sort that we will describe is something of a classic in Computer Science. It is not efficient. In fact, you would be hard pressed to convince any person to use this sort of method when sorting things by hand. It works for computers because they will do whatever you tell them, even if it is extremely repetitive and pedantic. It is only taught broadly because it is so remarkably simple to describe and code.

The basic idea of the BUBBLE SORT is that you want to run through the array and look at items that are next to one another. If two items are out of order, you swap them. One pass through the array will not get it sorted unless it was very close to sorted to begin with. However, if you repeat this process over and over, the array will eventually get to a situation where it is sorted. Using this description, there are a few ways in which the bubble sort can be written. They all have an inner loop that looks something like the following.

```
for(i <- 0 until a.length-1) {
    if(a(i) > a(i+1)) {
        val tmp=a(i)
        a(i)=a(i+1)
        a(i+1)=tmp
    }
}
```

The end index of this loop can change over different iterations to make it more efficient, but the idea is the same. The value i runs through the array comparing each element to the one after it. If the first is larger than the second, then they do a swap.

The swap code is the three lines inside of the if. To picture what this is doing, imagine the analogy of cars in a parking lot. The tmp variable is an extra space where you can move one car. So you start by moving the first car to the empty space. After that you move the