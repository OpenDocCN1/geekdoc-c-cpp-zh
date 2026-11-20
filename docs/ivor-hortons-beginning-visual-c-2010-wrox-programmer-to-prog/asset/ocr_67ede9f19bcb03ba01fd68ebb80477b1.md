```
}
// Function comparing a constant with a CBox object
bool operator>(const double& value, const CBox& aBox)
{
    return value > aBox.Volume();
}
```

You'll be using the CBox class definition again a few pages down the road in this chapter, so make a note that you'll want to return to this point in the book.

# How It Works

In this example, I have changed the CBox class members a little. I have deleted the destructor because it isn't necessary for this class, and I have modified the constructor to ensure that the m_Length member isn't less than the m_Width member. Knowing that the length of a box is always at least as big as the width makes the add operation a bit easier. I've also added the ShowBox() function to output the dimensions of a CBox object. Using this, we'll be able to verify that our overloaded add operation is working as we expect.

The output from this program is:

```
aBox dimensions are 10 4 3
bBox dimensions are 10 4 6
```

This seems to be consistent with the notion of adding CBox objects that we have defined, and, as you can see, the function also works with multiple add operations in an expression. For the computation of bBox, the overloaded addition operator will be called twice.

You could equally well have implemented the add operation for the class as a friend function. Its prototype would then be this:

```
friend CBox operator+(const CBox& aBox, const CBox& bBox);
```

The process for producing the result would be much the same, except that you'd need to use the direct member selection operator to obtain the members for both arguments to the function. It would work just as well as the first version of the operator function.

# Overloading the Increment and Decrement Operators

I'll briefly introduce the mechanism for overloading the increment and decrement operators in a class because they have some special characteristics that make them different from other unary operators. You need a way to deal with the fact that the ++ and -- operators come in a prefix and postfix form, and the effect is different depending on whether the operator is applied in its prefix