+   (q) fclose causes the buffer to be emptied.
+   (r) stderr is a standard error function with a prototype in < stdio.h>.
+   (s) EOF returns a special character.
+   (t) Only one file can remain open at any point of time.

+   2. State what the following programs do.

```
(a) #include <stdio.h>
int main()
{
    int alpha,i;
    FILE *fp;
    fp=fopen("ss.doc","wb");
    if(fp==NULL)
        printf("could not open file\n");
    else
    {
        for (i=0; i<99; i++)
            fprintf(fp," %d", 100);
        fclose (fp);
        /*now read the contents*/
        fp=fopen ("ss.doc","rb");
        for (i=0; i<100; i++)
        {
            fscanf(fp,"%d", &alpha);
            printf( " %d", alpha);
        }
        fclose (fp);
    }
}
```

```
(b) #include <stdio.h>
int main()
{
    int alpha;
    FILE *fp,*fw, *fa;
    fr=fopen("ss.doc","r");
    fa=fopen("as.doc","a");
    do
    {
        alpha=fgetc(fr);
        fputc(alpha, fa);
        putchar(alpha);
    }while(alpha!=EOF);
    fclose (fr);
    fclose (fa);
}
```

```
(c) #include <stdio.h>
#include<string.h>
int main()
{
    int i;
```