```
Memo1->Lines->Append("Models quantity which satisfy definite
conditions=" + IntToStr(sch));
Memo1->Lines->Append(" Model parameters at minimal maximal deviation:");
Memo1->Lines->Append(FloatToStr(mb[1][1])+" + "+FloatToStr(mb[1][2])+" +
" +FloatToStr(mb[1][3])+" + "+FloatToStr(mb[1][4])+" + "+IntToStr(fb[1])+" +
" +IntToStr(pb[1])+" + "+IntToStr(tb[1]));
Memo1->Lines->Append(" Model parameters at the average deviations minimal
sum:");
Memo1->Lines->Append(FloatToStr(mb[2][1])+" + "+FloatToStr(mb[2][2])+" +
" +FloatToStr(mb[2][3])+" + "+FloatToStr(mb[2][4])+" + "+IntToStr(fb[2])+" +
" +IntToStr(pb[2])+" + "+IntToStr(tb[2]));
Memo1->Lines->Append(TimeToStr(Time()));
}
```

```
/////
void __fastcall TForm1::MNN2Click(TObject *Sender)
{
    tol = 1;
    Button3Click(Sender);
    FILE* file = fopen("auto-date.txt", "r");
    n1 = 0;
    char strip[10];
    while (!feof(file))
    {
        fscanf(file, "%s", &strip);
        n1++;
        date[n1] = StrToDate(AnsiString(strip));
    }
    fclose(file);
    float fnum;
    FILE* file2 = fopen("auto-date.txt", "r");
    for (i = 1; i <= n1; i++)
    {
        fscanf(file2, "%s", &strip);
        data[i] = StrToFloat(AnsiString(strip));
    }
    fclose(file2);
}
```

```
/////
void __fastcall TForm1::MNN3Click(TObject *Sender)
{
    tol = 2;
    Button3Click(Sender);
    FILE* file = fopen("date.txt", "r");
    n1 = 0;
    char strip[10];
    while (!feof(file))
    {
        fscanf(file, "%s", &strip);
```