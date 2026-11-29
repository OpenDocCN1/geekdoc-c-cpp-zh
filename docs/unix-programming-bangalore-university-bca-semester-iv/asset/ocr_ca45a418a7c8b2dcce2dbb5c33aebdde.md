```
-rw-r--w-. 1 bca bca 70 May 19 2009 zzz
-rwxrwxrwx 1 bca bca 6 May 18 2009 zzzz
enter the file name
zzz
enter permission to be changed in numeric format ( 755 format)
642
-rw-r--w-. 1 bca bca 70 May 19 2009 zzz
-rwxrwxrwx 1 bca bca 6 May 18 2009 zzzz
#creating a directories and transferring files
clear
#rm -r $dir1 $dir2
echo
echo ====================================
echo CREATING AND MOVING FILES
echo ====================================
echo
echo Creating first directory and sorting 5 files
echo --------------------------------------
echo
echo Enter first directory name
read dir1
mkdir $dir1
cd $dir1
touch f1 f2 f3 f4 f5
echo $dir1 contains
ls
cd ..
echo
echo Creating second directory
echo --------------------------------------
```