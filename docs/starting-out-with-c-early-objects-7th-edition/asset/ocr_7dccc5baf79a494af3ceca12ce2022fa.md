High Adventure Travel Agency offers four vacation packages for thrill-seeking customers. Each has its own rates and options and can be customized to meet individual customer preferences. This case study develops a modular program that calculates and itemizes charges for these packages.

# 6.18 Tying It All Together: Glowing Jack-o-lantern

Functions are not just practical. They are fun. True, they let you simplify programs by breaking them into smaller modules. And they minimize repetitive code. If you need to do the same thing several different times in a program, you can just write a function to do it, call that function from different places in the program instead of writing the same block of code more than once. But they also let you do new and fun things. This is because even though the function code is the same, it will behave differently every time it's called with different arguments.

For example, we could write the following printSpaces function and each time it will print a different number of spaces depending on the value passed to its parameter n.

```
void printSpaces(int n)
{
    for (int space = 1; space <= n; space++)
        cout << " ";
}
```

Now that may not sound like fun, but let's see how we can use it to modify the colored alphabet program we created in Chapter 5's Tying It All Together section. We will make the letters appear to "climb down" a set of stairs by moving them across the screen as they are displayed. So that they will all fit on one screen, we will print them in pairs.