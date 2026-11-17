
stob:   /* f2==2; */
/* generating ends here */

### Function: calculating OKK criteria

```c
/*********************************************************************/
/*                                                                   */
/*  Function: calculating OKK criteria                               */
/*         called from super ( okk3.c )                              */
/*********************************************************************/
void romc(int** ns, int* ms, int** ls, int* na, int** rc,
          int** sa, int** sb, int** ta, int** tb,
          float** cr, float*** r, float alfa, unsigned int nm,
          unsigned int m, unsigned int na, unsigned int nb,
          int s, int* nc, float* kr)
{
    int     i, i1, i2, j1, j2;
    int     k, k0, ks, h, hl, h2;
    float   a, krt, krtJ2, krtJrs, krtJd;
    //double sqrt();
    ms[0]=0; for (i=1; i<=k1+1; i++) ms[i]=0;
    for (i=0; i<=2*h+1; i++)
        for (j=0; j<=k1+1; j++) ns[i][j]=0;
    for (j=1; j<=1; --nc[j1+1]++)
        for (j2=1; j2<=2+nhy2; j2++) {
            k=1;
            ksa[j] = (j<=nc[j1] ? h+ks+na+j1 : h+ks+na+j1)*sb[j][2]);
            if (krt==0) {
                for (h=1; h<=1+hl; h++) {
                    if ((ms[h-1]>ks) && (ks>ms[h])) {
                        ms1=ms[h-1]; ns1[1]=ns1[h-1]; ns2[2]=ns2[h-1];
                    }
                }
                ms[h]=ks; ns[1][h]=j1; ns[2][h]=j2; goto bre;
            } /* &&& */
        } /* h, 1, 1' */
    hrec: } /* h 1,1 */ ma, j2, nb; */
    krn=0.0; k0=0;
    for (i=1; i<=k1; i++) if (ms[i]>0) k0=k0+1;
    for (i=0; i<=2*i+1; i++)
        for (j=1; j<=k; j++) {
            cr[i][s]=0.0; rc[i][j]=0.0;
            j=1; *nc=0; a=0.0;
            for (k=1; k<=k0+k1; k++) {
                i1=ns[1][k]; i2=ns[2][k];
                if (ns[1][k]==1 && ns[2][k]==1) goto spak;
                rc[1][1]=rc[1][2]=j; j=1;
                (*nc)=(*nc)+1;
                a=a+ms[k]; ns[1][k]=1; ns[2][k]=1;
            spal:
                krn=(float) k1; k0=0;
                krn=(float) k1; k0=0;
                cr[1][s]=a; /* number of pairs on step s */
                cr[2][s]=krn; /* percentage of inconsistent pairs on step s */
                krt=0.0;
                for (i=1; i<=*nc; i++) {
                    j1=rc[1][i]; j2=rc[2][i]; a=0.0;
                    for (i1=1; i1<=j1; i1++) {
                        if (i2+11-i1+2<=nc=ma+i2) { i1=th1[j]; j=j+1;
                            for (h2=th1[b2]; a=a+rh1[h2]; } } } }

    for (i1=1; i1<=nb; i1++) {
        if (sb[j2][i1]>0) {
            h1=ta[i1]; j=j+1;
            for (i2=1; i2<=nb; i2++) {
                if (sb[j2][i2]>0) {
                    h2=ta[i2]; a += r[h1][h2];
                    a = (float) a / j * sqrt((double) m); krt = krt + a; /* * 1, mc */
                    *kr = (float) krt / *nc;
                    cr[3][s] = (float) *kr / nb; // intracluster distances sum */
                    /* On A by A */
                }
            }
        }
    }
    *kr = krn + alfa * krt;
    if (*kr == 0.0) *kr = (float) 1.0e-04 * (mm - n);
    cr[4][s] = *kr; /* combined criterion */

    /*Criterion of paired intrastar distances for J2*/
    /*J2=summ_by_cluster (summ_by_cluster_objects pairs_count*/
    /*as clusters are divided to two groups, it's a bit complicated */
    krtJ2=0.0;
    for (i=1; i<=*nc; i++) {
        j1=rc[i][1]; j2=rc[i][2]; a=0.0; j=0;
        for (i1=1; i1<=na; i1++) //dipol from A and (A+B)
        {
            if (sa[j1][i1]>0)
            {
                h1=ta[i1];
                for (i2=i1+1; i2<=na; i2++) //second object from A
                {
                    if (sa[j1][i2]>0)
                    {
                        h2=ta[i2]; a=a+r[h1][h2]*r[h1][h2];
                        j=j+1; // square distances.
                    }
                }
                for (i2=1; i2<=nb; i2++) // second object from B
                {
                    if (sb[j2][i2]>0)
                    {
                        h2=ta[i2]; a=a+r[h1][h2]*r[h1][h2];
                        j=j+1;
                    }
                }
            }
        }
        for (i1=1; i1<=nb; i1++) //Pairs from B and B
        {
            if (sb[j2][i1]>0)
            {
                h1=tb[i1];
                for (i2=i1+1; i2<=nb; i2++) // second object from B
                {
                    if (sb[j2][i2]>0)
                    {
                        j=j+1;
                        h2=tb[i2]; a=a+r[h1][h2]*r[h1][h2];
                    }
                }
            }
        }
        a=(float) a/j; krtJ2=krtJ2+a;
    }
    //Calculating external criteria; [Jab = krt]
    // Criterion Jrs = (Jx - Jab) / Jab, Jx = krtJ2
    if (krtJd == 0)
    { krtJrs = krtJ2 - krt;
    }
    else
    { krtJrs = 0;
      cr[5][s]=krtJrs; // saving result
      // Criterion Jd = Jx / Jab; Jx = krtJ2
      if (krtJd == 0)
      { krtJd = krtJ2 / krt;
      }
      else
      { krtJd = 0;
        cr[6][s]=krtJd; // saving result
      }
    }
} /* OKK criteria end here */
```

### Function: debug interd distances output

```c
/*==========================================================*/
/* * Function: debug interd distances output * /
/* r[1:n][1:n] */
void ptnmfr(float** r, unsigned int n, FILE* vivod)
{
    int j1,j2;
    fprintf(vivod,"\n");
    fprintf(vivod,"\n<H2> interd distances table</H2> \n");
    fprintf(vivod,"\n<TABLE BORDER=1><TR> <TD><B></TD>");
    for (j2=1;j2<=n;j2++) fprintf(vivod," <TD><B>%d</B></TD>", j2);
    fprintf(vivod,"</TR>");
    for (j1=1;j1<=n;j1++)
    {
        fprintf(vivod,"<TR><TD> %d</TD>", j1);
        for (j2=1;j2<=n;j2++) fprintf(vivod," <TD><B>%f</B></TD>", r[j1][j2]);
        fprintf(vivod,"</TR>");
    }
    fprintf(vivod,"\n</TABLE>");
} /* debug output ends here */
```

### Function: debug output of list of ranged dots pairs

```c
/*==========================================================*/
/* * Function: debug output of list of ranged dots pairs * /
/* p[1:2][1:1] */
void pdip(float** r, int** p, unsigned int l, FILE* vivod)
{
    int i, j1, j2;
    fprintf(vivod, "\n");
    fprintf(vivod, "\n <H2> list of data pairs, <BR> ");
    fprintf(vivod, "\n (ranged by interdot distances</H2> \n");
    fprintf(vivod, "\n<TABLE BORDER=1>\n");
    //for (i=1;i<=l;i++)
    for (i=0;i<=l+1;i++)
    {
        j1=p[1][i];
        j2=p[2][i];
        fprintf(vivod, "\n<TR><TD><B>%d</B></TD><TD>%3d</TD><TD>%3d</TD><TD>%9.5f</TD><TD></TR>\n", i, j1, j2, r[j1][j2]);
    }
    fprintf(vivod, "\n</TABLE>\n");
} /* debug output ends here */

/* *************************************************************** */
/* *************************************************************** */
/* Function: debug output of cluster matrices */
/* ss[1:na][1:na] N sb[1:nb][1:nb] */
void passh(int** ss, unsigned int n, int s, FILE* vivod)
{
    int j1, j2;
    fprintf(vivod, "\n");
    fprintf(vivod, "\n %3d : s", s);
    fprintf(vivod, "\n</H2> cluster matrix </H2> \n");
    fprintf(vivod, "\n<TABLE BORDER=1>\n");
    fprintf(vivod, "\n<TR><TD></TD><TD><B>%d</B></TD><TD></TR>\n", s);
    for (j1=1;j1<=n;j1++) fprintf(vivod, "\n<TD>%3d</TD>", j1);
    fprintf(vivod, "\n</TR>\n");
    for (j2=1;j2<=n;j2++)
    {
        fprintf(vivod, "\n<TR>");
        for (j1=1;j1<=n;j1++) fprintf(vivod, "\n<TD>%3d</TD>", ss[j1][j2]);
        fprintf(vivod, "\n</TR>\n");
    }
    fprintf(vivod, "\n</TABLE>\n");
    fprintf(vivod, "\n debug output ends here ");
} /* debug output ends here */

/* *************************************************************** */
/* *************************************************************** */
/* Function: debug output of vectors da[1:na], db[1:nb]. */
/* ms[1:1] and matrix ns[1:2][1:1] */
void pdm(int** da, int* db, int ns, int** as, unsigned int nb,
         unsigned int l, int s, FILE* vivod)
{
    int j;
    fprintf(vivod, "\n<PRE>"); fputs(STROKA, vivod);
    fprintf(vivod, "\n %3d : s", s);
    fprintf(vivod, "\n Vector da[1:na] \n");
    for (j=1; j<=l; j++) fprintf(vivod, "\n%3d ", j);
    fprintf(vivod, "\n");
    for (j=1; j<=l; j++) fprintf(vivod, "\n%3d ", da[j]);
    fprintf(vivod, "\n");
    for (j=1; j<=nb; j++) fprintf(vivod, "%3d ", j);
    fprintf(vivod, "\n");
    for (j=1; j<=nb; j++) fprintf(vivod, "%3d ", db[j]);
    fprintf(vivod, "\n");
    for (j=1; j<=k1; j++) fprintf(vivod, "[1]%3d ", j);
    for (j=1; j<=k1; j++) fprintf(vivod, "%3d ", as[j]);
    fprintf(vivod, "\n");
    fprintf(vivod, "[1]\n", s);
    for (j=1; j<=k1; j++) fprintf(vivod, "%3d ", j);
    fprintf(vivod, "\n");
    for (j=1; j<=k1; j++) fprintf(vivod, "%3d ", ns1[j][j]);
    fprintf(vivod, "\n");
    fprintf(vivod, "[1]\n", s);
    for (j=1; j<=k1; j++) fprintf(vivod, "%3d ", j);
    fprintf(vivod, "\n");
    for (j=1; j<=k1; j++) fprintf(vivod, "%3d ", ns2[j][j]);
    fprintf(vivod, "\n</PRE>"); fputs(STROKA, vivod);
} /* debug output ends here */
```

### Function: printing vector cr[0:4][s]

```c
/* ******************************************************************* */
/* * Function: printing vector cr[0:4][s] * / /up to 6!
void proc(float ** cr, int s, FILE* vivod, int skon)
{
    if (s==1){
        fprintf(vivod, "\n <H2> Criteria values<BR >");
        fprintf(vivod, " for steps s = 1, 2, .... skon </H2>");
        fprintf(vivod, "\n<TABLE BORDER=1>");
        fprintf(vivod, "<TR> <TD><B>S</B></TD>
        <TD><B>L</B></TD> <TD><B>CR(L)</B></TD>
        <TD><B>CR(L)</B></TD> <TD><B>CR(L)</B></TD>
        <TD><B>CR(L)</B></TD> <TD><B>CR(L)</B></TD>
        <TD><B>CR(L)</B></TD> <TD><B>CR(L)</B></TD>
        <TD><B>CR(L)</B></TD> <TD><B>CR(L)</B></TD>
        <TD><B>CR(L)</B></TD> <TD><B>CR(L)</B></TD>
        <TD><B>CR(L)</B></TD> <TD><B>CR(L)</B></TD>
    }
} /* printing vector cr end */
```

### Function: printing clustering results

```c
/* ******************************************************************* */
/* * Function: printing clustering results * /
/* *
/* * if (from>0) and (ok3.c == *)
void pech2(int* s,
           int* iab, int* jtab, int* th, int** aa, int** sb, int** rc,
           float** cr, float kr, unsigned int m, unsigned int na,
           unsigned int nb, int hans, int mc, int s, int k1, int k2,
           FILE* vivod)
```
