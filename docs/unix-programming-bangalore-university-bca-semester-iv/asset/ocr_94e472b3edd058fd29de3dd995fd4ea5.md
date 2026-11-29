```
echo "3. usage of UNIQ command"
echo "4. usage of rm -r command"
printf " enter your choice."
read ch
case $ch in
1) printf "enter no of lines to display."
read line
echo last $line lines of file str3
tail -$lin str3;;
2) cmp str3 str4;;
3) cat str3 | sort | uniq;;
4)echo enter subdir name
read subdir
mkdir $subdir
cd $subdir
touch file1 file2
echo current dir is 'pwd'
cd ..
if rm -r $subdir
then
echo $subdir removed successfully
fi;;
*) echo invalid choice;;
esac
```

# OUTPUT:

+   1. usage of tail command
+   2. usage of cmp command
+   3. usage of UNIQ command
+   4. usage of rm -r command
+   enter your choice:1