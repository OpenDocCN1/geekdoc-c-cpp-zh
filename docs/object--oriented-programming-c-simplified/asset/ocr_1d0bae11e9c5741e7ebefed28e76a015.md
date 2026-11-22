```
rw.get(ch);
while(rw.eof() == -0)
{
    cout.put(ch);
    rw.get(ch);
    count++;
}
cout << "\nNumber of character in file :- " << count << endl;
rw.close();
}
```

**OUTPUT :**
Data read from file
MPSTME, NMIMS UNIVERSITY MUMBAI
HANDLING IN C
Number of character in file :- 46

![](bbox=[0.233, 0.443, 0.763, 0.583])

Figure 12.5. Output screen of program 12.13.

**EXPLANATION :** The program opens the file demo1.txt in read mode. It reads file character by character and increments count in each iteration. Out of while loop, count displays number of character in the file. Note you have to add 4 extra for new line characters if you counter check the output by finding number characters manually.

# 12.6 RANDOM ACCESS IN FILE

Random access means reading data randomly from any where in the file. For this purpose we need to set the position of the file pointer first in the file and then read the data. C++ file stream classes provides the following functions for the manipulation of file pointer any where in the file. With the help of these functions we can access data in random fashion.

+   (a) Seekg()
+   (b) seekp()
+   (c) tellg()
+   (d) tellp()