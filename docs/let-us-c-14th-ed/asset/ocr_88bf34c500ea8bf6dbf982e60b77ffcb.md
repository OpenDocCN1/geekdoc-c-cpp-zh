```
message();
return 0;
}
void message()
{
printf("Can't imagine life without C\\n");
main();
}
```

(d) A function can be called any number of times. For example,

```
# include <stdio.h>
void message();
int main()
{
message();
message();
return 0;
}
void message()
{
printf("Jewel Thief!\\n");
}
```

(e) The order in which the functions are defined in a program and the order in which they get called need not necessarily be same. For example,

```
# include <stdio.h>
void message1();
void message2();
int main()
{
message1();
message2();
return 0;
}
void message2()
{
printf("But the butter was bitter\\n");
}
```