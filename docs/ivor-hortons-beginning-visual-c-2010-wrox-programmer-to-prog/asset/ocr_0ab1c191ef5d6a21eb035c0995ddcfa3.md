Executing the next statement that outputs the name corrupts the object myName. You can clearly see that this is the case from the Locals window for main() in Figure 11-13.

![](bbox=[0.09, 0.17, 0.6, 0.26])

FIGURE 11-13

On the reasonable assumption that the stream output operations work okay, it must be your getName() member doing something it shouldn't. Restart the debugger once more, but this time use Step Into when execution reaches the output statement. When execution is at the first statement of the getName() function, you can step through the statements in the getName() function using Step Over. Watch the Context window as you progress through the function. You will see that everything is fine until you execute the statement:

```
```cpp
strcpy(pName+strlen(pName)+1, pSurname); // Append second name after the space
```
```

This statement causes the corruption of pSurname for the current object, pointed to by this. You can see this in the Locals window in Figure 11-14.

![](bbox=[0.09, 0.54, 0.6, 0.63])

FIGURE 11-14

How can copying from the object to another array corrupt the object, especially because pSurname is passed as an argument for a const parameter? You need to look at the address stored in pName for a clue. Compare it with the address contained in the this pointer. The difference is only 20 bytes — they could hardly be closer really! The address contained for the position in pName is incorrect, simply because you forgot that copying a space to overwrite the terminating '\0' in the pName array means that strlen(pName) can no longer calculate the correct length of pName. The whole problem is caused by the statement:

```
```cpp
pName[strlen(pName)] = ' '; // Append a space
```
```

This is overwriting the '\0' and thus making the subsequent call to strlen() produce an invalid result.