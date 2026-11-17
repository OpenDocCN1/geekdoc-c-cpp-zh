check for this on line 6, and then print the position on line 7 if 'spring' was found.

Note that we added 1 to our 'counter' variable in this case, because even though Python starts counting items in a list from zero as we know, we humans tend to count lines of text starting from 1. So try running this code, changing what to search for on line 4, and see your results.

![](bbox=[0.5, 0.05, 0.94, 0.33])

# Finding and changing your position

Let's go back to binary files for a moment – and specifically, loading them one byte at a time, like we did in Listing 86. As we work our way through the file, Python keeps track of exactly which byte we're reading, i.e. our position in the file. We can get Python to 'tell' us this information, and indeed jump into a different position in the file if we want to.

In the following example, we work with the 'image.dat' file again. We ask the user to enter a number (between 0 and 255), and our program will show which bytes in the file contain that number – in other words, where that number appears in the file. In addition, we ask the user to enter an 'offset', which is the position from which we start searching. So if the file is 100KB in size, or around 100,000 bytes, if we enter 50,000 for the offset, Python will only start searching after that point (the second half of the file). Let's see how this works:

```
LISTING 89:
1 num = int(input("Enter a number to find in
2 image.dat: "))
3 offset = int(input("Enter an offset to search from: "))
4
5 with open("image.dat", "rb") as myfile:
6     myfile.seek(offset)
7
8 byte = myfile.read(1)
9 while byte != b"":
10     if ord(byte) == num:
11         print(num, "found at position", myfile.tell() - 1)
12     byte = myfile.read(1)
```

There's a lot of functionality packed into a small chunk of code here, so let's go through it. First off we get two integer numeric values – a number to search for, and the

offset in the file where the search should begin – from the user. Next, we open 'image.dat' in read-only binary mode, and then on line 5, we 'seek' or jump to the position that the user specified. When you first test this program, use 0 (zero) for the offset, and then try changing it to see the difference it makes.

On line 7 we read a byte from the current offset in the file and store it in our 'byte' variable, in preparation for the following loop. Note that every time we use 'read', Python updates its own internal position counter for the file. When we want to know this position, we ask Python to 'tell' us, as you can see on line 10. Because 'read' increments the position, by the time we use 'tell' on line 10 its position is now after where the number was found. So we subtract 1 from the result to get the true location where the number was found.

Try searching for any number between 0 and 255, and this program will show you exactly which bytes contain those numbers. Then try changing the offset to remove results from earlier bytes.

# Tip

You know that 'seek' changes the current position in the file for subsequent 'read' operations. But what if you want to go back to the beginning of the file and start reading from there again? The answer is simple: just specify zero as the offset – so use 'myfile.seek(0)'.