tells the cut program to display the second field only. The following demonstrates using the cut program in a shell script:

```
#!/bin/sh
# adds up the size of all files
sizes='ls -l | cut -b 29-38'
total=0
for i in $sizes
do
    total=`expr "$total" + "$i"`
    echo $i
done
echo $total
```

If this code is stored in a file named sizes.sh, then executing it produces the following output:

```
ahover@vide> ls -l
-rwxr---r-- ahhover fusion 72 Sep 2 18:05 data2.txt
-rwxr-xr-x ahhover fusion 176 Sep 3 15:57 sizes.sh
ahover@vide> sizes.sh
72
176
248
ahover@vide>
```

This example uses the cut program to parse the characters in positions 29–38 on each line into the variable sizes. It then uses the expr program to total the sizes and prints out the total.

Two more advanced string processing programs are sed and awk. They are actually complex enough to be considered scripting languages by themselves. It is possible to write script programs entirely in sed or awk. However, sed and awk are more commonly used as shell external programs. The sed program is like an advanced version of the tr program; it can be used to search for and replace strings within the given input data, displaying the results. The following example uses the file data2.txt from above:

```
ahover@vide> sed s/e/o/g < data2.txt
Tho cat wont up tho troo
Tho dog chasod tho stick
Tho turtole took a nap
ahover@vide>
```