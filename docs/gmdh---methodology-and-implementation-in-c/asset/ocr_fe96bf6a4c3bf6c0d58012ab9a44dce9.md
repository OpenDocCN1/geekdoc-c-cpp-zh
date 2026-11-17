```
fprintf(vivod, "<TABLE BORDER=1><TR><TD><I> L</I></TD>"
"<TD><I>CRN=(n-1)/L</I></TD>" "<TD><I>CRT(AB)+CRT(BA)</I></TD>"
"<TD><I>CRN+CRT+CRT</I></TD><TR><TD>" n");
fprintf(vivod, "<TR>");
for (j=1; i<=4; j++) fprintf(vivod, " <TD> B>=%10.4f</B></TD>", cr[j][i]);
fprintf(vivod, "</TR></TABLE>");
fprintf(vivod, "<BR>\n Used criteria value: kr =<B><I>%10.8f</I></B>",
kr);
fprintf(vivod, "<PRE>\n"); fprintf(STROKA, vivod);
}
/* printing ends here (op=2) */
```

```
/* Function: allocating memory for 2d float array */
float**
2falloc(unsigned int m, unsigned int n)
{
int i;
float **a2;
a2=(float**) farcalloc(m+1, sizeof(float*));
for (i=0;i<=m;i++)
a2[i]=(float*) farcalloc(n+1, sizeof(float));
if (a2)==NULL)
puts ("\n Not enough memory!");
puts ("\n Function 2falloc() in [ okfk.c ] ");
exit(1); }
return(a2);
}
/* ** 2falloc() ends */
```

```
/* Function: freeing 2d array memory */
void i2free(float** a2, unsigned int m)
{
int i;
for (i=0;i<=m;i++) farfree(a2[i]);
farfree(a2);
}
/* ** i2free() */
```

```
/* Function: allocating memory for 2d integer array */
int**
i2falloc(unsigned int m, unsigned int n)
{
int i;
int **a2;
a2=(int**) farcalloc(m+1, sizeof(int*));
for (i=0;i<=m;i++)
a2[i]=(int*) farcalloc(n+1, sizeof(int));
if (a2)==NULL)
puts ("\n Not enough memory!");
puts ("\n Function i2falloc() in [ okfk.c ] ");
exit(1); }
```