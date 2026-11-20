The multiply operation is easy. It represents the process of creating a box to contain n boxes, where n is the multiplier. A simple solution would be to take the width and length of the object to be packed and multiply the height by n to get the dimensions for the new cBox object. You can make it a little cleverer by checking whether or not the multiplier is even and in this case stack the boxes side by side by doubling the width and multiplying the height by half of n. This mechanism is illustrated in Figure 8-5 with examples of the cBox objects resulting from multiplying a box by 3 and 6.

![](bbox=[0.15, 0.23, 0.85, 0.65])

# FIGURE 8-5

Of course, you don't need to check which is the larger of the length and width for the new object because the constructor sorts it out. You can write the operator*() function as a member function with the left operand as a cBox object like this:

```
// CBox multiply operator this*n
CBox operator*(int n) const
{
    if(n < 2)
        return CBox (m_length, m_Width, n*Height); // n odd
    else
        return CBox (m_length, 2.0*m_Width, (n/2)*m_Height); // n even
}
```

You use the $ operator to determine whether n is even or odd. If n is odd, the value of n$2 is 1 and the if condition is true. If it's even, n$2 is 0 and the condition is false.