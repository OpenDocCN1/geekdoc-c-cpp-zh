```
{
puts(ptr);
ptr++;
}
```

```
51. string_manipulation(char[][10]);
main()
{
char arr[][10]={"Hello","Students"};
string_manipulation(arr);
printf("%s %s ",arr[0],arr[1]);
}
string_manipulation(char arr[][10])
{
strcpy(arr[1],"Readers!!");
}
```

```
52. string_manipulation(char(*[])[10]);
main()
{
char arr[][10]={"Hello","Students"};
string_manipulation(arr);
printf("%s %s ",arr[0],arr[1]);
}
string_manipulation(char (*arr)[10])
{
strcpy(arr[1],"Readers!!");
}
```

```
53. string_manipulation(char[][10]);
main()
{
char arr[][10]={"Hello","Students"};
string_manipulation(arr);
printf("%s %s ",arr[0],arr[1]);
}
string_manipulation(char arr[][10])
{
strcpy(arr[1],"Readers!!");
}
```

```
54. char[20] print_string()
{
char str[20]="Strings!!";
return str;
}
main()
{
puts(print_string());
}
```