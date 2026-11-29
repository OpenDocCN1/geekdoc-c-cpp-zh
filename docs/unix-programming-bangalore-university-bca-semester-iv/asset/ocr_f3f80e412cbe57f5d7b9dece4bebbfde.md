```
i='expr $i + 1'
done
```

# OUTPUT:

Enter an integer(>0)
5
5 * 1 = 5
5 * 2 = 10
......
5 * 10 = 50

# Program 27 : # SHELL SCRIPT TO REVERSE A STRING.

```
clear
echo "enter a string"
read str
echo " given string is $str"
len=`expr length $str`
rstr=""
while [ $len -gt 0 ]
do
ch=`expr $str | cut -c $len`
rstr=$rstr$ch
len=`expr $len - 1`
done
echo "the reverse string is" $rstr
```

# OUTPUT:

enter a string
nalini
given string is nalini
the reverse string is inilan