# Program 16: SCRIPT TO CHECK FILE IS EXECUTABLE OR NOT

```
echo Enter the file name
read file
if [ -x $file ]
then
echo "File has execute permission"
else
echo "File does not have execute permission"
fi
```

OUTPUT:
Enter the file name
bcafile
File has execute permission

# Program 17: SCRIPT TO CHECK STATEMENT IS TRUE OR FALSE

```
a=10
b=20
if [ $a -lt 100 -a $b -gt 15 ]
then
echo "$a -lt 100 -a $b -gt 15 : returns true"
else
echo "$a -lt 100 -a $b -gt 15 : returns false"
fi
```

OUTPUT:
10 -lt 100 -a 20 -gt 15: returns true

# USING IF...ELIF...ELSE...FI STATEMENT

# Program 18: SCRIPT TO CHECK FILE.

```
clear
echo Enter filename
read file
if [ -r $file ]
```