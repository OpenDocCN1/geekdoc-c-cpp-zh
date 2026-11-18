```
public void printNeatly ()
{
    System.out.println ("Name: " + name);
    System.out.println ("Position: " + x + ", " + y);
    return;
}
```

```
public double distanceFrom (int someX, int someY)
{
    return Math.sqrt ((double) (((someX - x) * (someX - x))
    + ((someY - y) * (someY - y))));
}
```

# Defining a class

That's all there is to it. Once the class has been defined we can start working on programs that use the class, which is what we'll come to in the next chapter. But first, some examples!

![](bbox=[0.2, 0.465, 0.7, 0.635])

# Example 1 – Bruce's library

Bruce has set up a small library in his hut. He naturally wants to keep records of the ducks who borrow his valuable books, and he has decided to develop a small Java program to help in this task. As a first stage he has decided to create a simple class to store details of the ducks who borrow. The first attempt will be limited to a single simple method to display the details of one duck borrower.

What does the class implementation file look like? We have already seen a class for storing the details of ducks in the chapter, so it might seem that this class would form a good starting point. But this is probably not so. The class in this chapter was developed for a particular application; the main aim was to track the ducks as they moved around on the pond. The task of keeping details of their book-borrowing activities is a very different thing indeed.

It is possible to generalise Bruce's requirement, and to develop a class for things that borrow. This is a reasonable step because, as we have seen before, there are many applications where things are borrowed by other things and applications where things are borrowed by ducks are, it must be admitted, rare.