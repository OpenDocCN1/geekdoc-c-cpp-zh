```
//File reading
float fnum;
FILE* file = fopen("data.txt", "r+");
fscanf(file, "%f", &fnum);
mn=StrToFloat(fnum);///initial value of multiplier
fscanf(file, "%f", &fnum);
mnStep=StrToFloat(fnum);///finish value of multiplier
fscanf(file, "%f", &fnum);
step=StrToFloat(fnum);///step of the multiplier mn changing
fscanf(file, "%f", &fnum);
summ=StrToFloat(fnum);///initial value of sum mistake
fscanf(file, "%f", &fnum);
P=StrToInt(fnum);///number of examples
fscanf(file, "%f", &fnum);
M=StrToInt(fnum);///number of variables
fscanf(file, "%f", &fnum);
N=StrToInt(fnum);///number of analogues
for (i=1;i<=P;i++)
for (j=0;j<=N;j++)
for (k=1;k<=M+1;k++)
{
fscanf(file, "%f", &fnum);
X[i][j][k]=StrToFloat(fnum);///initial value of sum mistake
}
fclose(file);
s1=0;
for (i=1;i<=N;i++)
{
L[i]=0;
for (j=1;j<=P;j++)
{
s=0;
for (k=1;k<=M;k++)
s+=X[j][k][i]*X[j][k][0]*X[j][k][i]*X[j][k][0];
L[i]=L[i]+sqrt(s);
}
Memo1->Lines->Append(" Euclidean distance between main point and analogue num
ber "+IntToStr(i)+" is "+FloatToStr(L[i]));
s1=s1+L[i];
}
s=0;
for (i=1;i<=N;i++)
{
La[i]=L[i]/s1;
Memo1->Lines->Append(" Weight (coefficient lambda) number "+IntToStr(i)+" is "
"+FloatToStr(La[i]));
s=s+La[i];
}
Memo1->Lines->Append(" Control sum of weights is "+FloatToStr(s));
do
```