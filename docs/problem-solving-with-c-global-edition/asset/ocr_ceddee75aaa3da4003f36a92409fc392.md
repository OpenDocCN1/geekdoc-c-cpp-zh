# DISPLAY 7.2 An Array in Memory

![](bbox=[0.2, 0.12, 0.85, 0.61])

For example, suppose your system is typical, the array a is declared as shown, and your program contains the following:

```
a[i] = 288;
```

Now, suppose the value of i, unfortunately, happens to be 7. The computer proceeds as if a[7] were a legal indexed variable. The computer calculates the address where a[7] would be (if only there were an a[7]), and places the value 238 in that location in memory. However, there is no indexed variable a[7], and the memory that receives this 238 probably belongs to some other variable, maybe a variable named more_stuff. So the value of more_stuff has been unintentionally changed. The situation is illustrated in Display 7.2.

Array indexes get out of range most commonly at the first or last iteration of a loop that processes the array. So, it pays to carefully check all array processing loops to be certain that they begin and end with legal array indexes.