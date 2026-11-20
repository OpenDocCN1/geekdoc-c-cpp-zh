printf ("%s\n", str1);
printf ("%s\n", str2);
return 0;
}
Output:
Hello
Hello

(e) #include <stdio.h>
int main()
{
printf (5 + "Good Morning");
printf ("%cln", "abcdefgh"[4]);
return 0;
}
Output:
Morning e

(f) #include <stdio.h>
int main()
{
printf ("%d %d %d\n", sizeof ('3'), sizeof ("3"), sizeof (3));
return 0;
}
Output:
4 2 4

[B] Fill in the blanks:
(a) "A" is a string whereas 'A' is a character .