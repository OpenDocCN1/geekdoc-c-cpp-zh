

```cpp
}
}
}
if (s != 0)
{
    for (j = n+1; j <= 2*n; j++)
    {
        for (i = n - 1; i >= 1; i--)
        {
            r = a[i][j];
            for (k = i + 1; k <= n; k++)
            {
                r = r - a[k][j] * a[i][k];
                a[i][j] = r;
            }
        }
    }
}

//1---------------------------------------------------------------------
void __fastcall TForm1::Button2Click(TObject *Sender)
{
    i = -1;
    do {
        i++;
        if (date[i] >= StrToDate(Edit1->Text))
        {
            Memo1->Lines->Append(IntToStr(i)+" "+DateToStr(date[i])+" "+
                FloatToStr(data[i]));
        }
    }
    while ((date[i] != StrToDate(Edit2->Text))&&(i != n1));
}

//2---------------------------------------------------------------------
void __fastcall TForm1::Button3Click(TObject *Sender)
{
    Panel1->Caption = "Prognosis program";
    Memo1->Visible = false;
    Edit1->Visible = false;
    Edit2->Visible = false;
    Edit3->Visible = false;
    Edit4->Visible = false;
    Edit5->Visible = false;
    Edit6->Visible = false;
    Label1->Visible = false;
    Label2->Visible = false;
    Label3->Visible = false;
    Label4->Visible = false;
    Label5->Visible = false;
    Panel1->Caption = "The certain date's prognosis";
    Memo1->Visible = True;
    if (d != 0)
    {
        Edit1->Text = IntToStr(d);
    }
    else
    {
        Edit1->Text = " 10 ";
        Edit2->Text = DateToStr(date[n1]+10);
    }
    Edit1->Text = " 10 ";
    Edit2->Text = " . ";
    Edit3->Text = " . ";
    Edit4->Text = " . ";
    Edit5->Text = " . ";
    Edit6->Visible = true;
    Edit2->Visible = true;
    Edit3->Visible = true;
    Edit4->Visible = true;
    Edit5->Visible = true;
    Edit6->Visible = true;
    Label1->Visible = true;
    Label2->Visible = true;
    Label3->Visible = true;
    Label4->Visible = true;
    Label5->Visible = true;
    Label6->Visible = true;
    Label7->Visible = true;
    Label8->Visible = true;
    Label12->Visible = true;
    Button1->Visible = true;
    Button3->Visible = true;
}

//
//-----------------------------------------------
void __fastcall TForm1::N4MenuClick(TObject *Sender)
{
    if (Application->MessageBoxA("Are you sure to exit?",
        "Exit",
        MB_OKCANCEL + MB_DEFBUTTON1)==IDOK)
        Close();
}

//
//-----------------------------------------------
void __fastcall TForm1::N2MenuClick(TObject *Sender)
{
    Sender1 = Sender;
    choice = 0;
    Button3Click(Sender);
    Panel1->Caption = "Model parameters calculation at the certain date";
    Memo1->Visible = true;
    if (d != 0)
    {
        Edit1->Text = IntToStr(d);
    }
    min = 100000;
    max = 0;
    max1 = 0;
    p = StrToFloat(Edit3->Text);
    f = StrToFloat(Edit5->Text);
    c = StrToInt(Edit4->Text);
    s = StrToInt(Edit2->Text);
    AnsiString s1 = DateToStr(StrToDate(Edit2->Text));
    s1.SetLength(5);
    k = StrToInt(Edit4->Text);
    n11 = 0;
    for (i = k; i <= n11; i++)
    {
        AnsiString strt = DateToStr(data[i]);
        strt.SetLength(5);
        if (strt == s1)
        {
            n11++;
            y1_1[n11].average = data[i];
            for (j = 2; j < k; j++)
            {
                y1_1[n11].average = y1_1[n11].average + data[i+j];
            }
            y1_1[n11].average = y1_1[n11].average / k;
            y1_1[n11].a = i;
            if (y1_1[n11].average > max)
            {
                max = y1_1[n11].average;
            }
            else if (y1_1[n11].average < min)
            {
                min = y1_1[n11].average;
            }
            max1 = max + y1_1[n11].average;
        }
    }
    max1 = max1 / n11;
    sredn = 0;
    for (i = 1; i <= n11; i++)
    {
        if ((y1_1[i].average - max1) < 0)
        {
            sredn = sredn + (-1) * (y1_1[i].average - max1);
        }
        else
        {
            sredn = sredn + (y1_1[i].average - max1);
        }
    }
    sredn = sredn / n11;
    n11 = 0;

    for (i = 501; i <= n1; i++)
    {
        AnsiString srt = DateToStr(date[i]);
        srt.SetLength(5);
        if (srt == s1)
        {
            n11++;
            y1[n11].average = data[i];
            for (j = 2; j < k; j++)
            {
                y1[n11].average = y1[n11].average + data[i+1-j];
            }
            y1[n11].average = y1[n11].average / k;
            y1[n11].n = i;
        }
    }

    Memo1->Lines->Append("Date=" + Edit2->Text);
    Memo1->Lines->Append("Maximal permissible value=" + FloatToStr(max));
    Memo1->Lines->Append("Minimal permissible value=" + FloatToStr(min));
    Memo1->Lines->Append("Average absolute fact-expectation deviation=" +
        FloatToStr(sredn));
    Memo1->Lines->Append("Average value=" + FloatToStr(max1));

    for (i = 1; i <= n11; i++)
    {
        rad1[i][1] = 1;
        rad1[i][2] = y1[i].n;
    }

    for (i = 1; i <= n11; i++)
    {
        for (j = 3; j <= p; j++)
        {
            rad1[i][j] = data[y1[i].n - d - c + (3-j)*f];
            for (k = 2; k <= f; k++)
            {
                rad1[i][j] = rad1[i][j] + data[y1[i].n - d - c + (3-j)*f + (1-k)];
                rad1[i][j] = rad1[i][j] / f;
            }
        }
    }

    for (i = 1; i <= p; i++)
        for (j = 1; j <= p; j++)
        {
            Szz[i][j] = 0;
            for (k = 1; k <= n11; k++)
                Szz[i][j] = Szz[i][j] + rad1[k][i] * rad1[k][j];
        }

    obr(p, Szz);
    if (s == 0)
        Memo1->Lines->Append("Upss");

    for (k = 1; k <= p; k++)
    {
        Svz[k] = 0;
        A[k] = 0;
        for (i = 1; i <= n11; i++)
            Svz[k] = Svz[k] + rad1[i][k] * y1_1[i].average;
    }
    for (k = 1; k <= p; k++)
        for (i = 1; i <= p; i++)
            A[k] = A[k] + Szz[k][i] * Svz[i];
    for (j = 3; j <= p; j++)
    {
        rad1[i][j] = data[n1 - c + (3-j)*f];
        for (k = 2; k <= f; k++)
        {
            rad1[i][j] = rad1[i][j] + data[n1 - c + (3-j)*f + (1-k)];
        }
        rad1[i][j] = rad1[i][j] / f;
    }
    }
    s = A[1] + A[2] * (n1 + d);
    for (j = 3; j <= p; j++)
        s = s + A[j] * rad1[i][j];
    Memo1->Lines->Append("Prognosis=" + FloatToStr(s));
    else {jdone = 0; }

    //Parameters calculation
    Memo1->Lines->Append(TimeToStr(Time()));
    sch = 0;
    min31 = 100000;
    min41 = 100000;
    min3 = 100000;
    min4 = 100000;
    d = StrToFloat(Edit1->Text);
    maxs = StrToFloat(Edit3->Text);
    abs_s = StrToFloat(Edit5->Text);
    s2_p = StrToFloat(Edit6->Text);
    k = StrToInt(Edit4->Text);
    n_y1 = 0;
    AnsiString S1 = DateToStr(StrToDate(Edit2->Text));
    S1.SetLength(5);
    for (i = 1; i <= n1; i++)
    {
        AnsiString strt = DateToStr(date[i]);
        strt.SetLength(5);
        if (strt == S1)
        {
            n_y1++;
            y1[n_y1].average = data[i];
            for (j = 2; j < k; j++)
            {
                y1[n_y1].average = y1[n_y1].average + data[i+1-j];
            }
            y1[n_y1].average = y1[n_y1].average / k;
            y1[n_y1].n = i;
        }
    }
    n11 = 0;
    i = n_y1 + 1;
    do
    {
        n11++;
        i--;
        y1_1[n11].average = y1[i].average;
        y1_1[n11].n = y1[i].n;
        i--;
        y1_2[n11].average = y1[i].average;
        y1_2[n11].n = y1[i].n;
    }
    while (i > 2);
    for (i = 1; i <= n11; i++)
    {
        rad1[i][1] = 1;
        rad1[i][2] = y1_1[i].n;
        rad2[i][1] = 1;
        rad2[i][2] = y1_2[i].n;
    }
    for (f = 1; f <= 30; f++)
    {
        ProgressBar1->Position = f;
        for (p = 1; p <= n11; p++)
            for (c = 0; c <= 365; c++)
                if (((f == 1) && (c == 0) && (c < 3)) ||
                    (((c - 2) * f + c + d < 501) && (c > 2)))
                {
                    max = 0;
                    for (i = 1; i <= n11; i++)
                        for (j = 3; j <= p; j++)
                        {
                            rad1[i][j] = data[y1_1[i].n - d - c + (3-j)*f];
                            for (k = 2; k <= f; k++)
                                rad1[i][j] = rad1[i][j] + data[y1_1[i].n - d - c + (3-j)*f + (1-k)];
                            rad1[i][j] = rad1[i][j] / f;
                        }
                    for (i = 1; i <= p; i++)
                        for (j = 1; j <= p; j++)
                        {
                            Szz[i][j] = 0;
                            for (k = 1; k <= n11; k++)
                                Szz[i][j] = Szz[i][j] + rad1[k][i] * rad1[k][j];
                        }
                    obr(p, Szz);
                    for (k = 1; k <= p; k++)
                    {
                        Svz[k] = 0;
                        A[k] = 0;
                        for (i = 1; i <= n11; i++)
                            Svz[k] = Svz[k] + rad1[i][k] * y1_1[i].average;
                    }
                    for (k = 1; k <= p; k++)
                        for (i = 1; i <= p; i++)
                            A[k] = A[k] + Szz[k][i] * Svz[i];
                    for (i = 1; i <= n11; i++)
                        for (j = 3; j <= p; j++)
                        {
                            rad2[i][j] = data[y1_2[i].n - d - c - (3-j)*f];
                            for (k = 2; k <= f; k++)
                                rad2[i][j] = rad2[i][j] + data[y1_2[i].n - d - c - (3-j)*f + (1-k)];
                            rad2[i][j] = rad2[i][j] / f;
                        }
                    s2 = 0;
                    for (i = 1; i <= n11; i++)
                    {
                        s = A[1] + A[2] * rad2[i][2];
                        for (j = 3; j <= p; j++)
                            s = s + A[j] * rad2[i][j];
                        s2 = s2 + fabs(y1_2[i].average - s);
                        if (fabs(y1_2[i].average - s) > max)
                            max = fabs(y1_2[i].average - s);
                    }
                    s2 = s2 / n11;
                    for (i = 1; i <= p; i++)
                        for (j = 1; j <= p; j++)
                        {
                            Szz[i][j] = 0;
                            for (k = 1; k <= n11; k++)
                                Szz[i][j] = Szz[i][j] + rad2[k][i] * rad2[k][j];
                        }
                    obr(p, Szz);
                    for (k = 1; k <= p; k++)
                    {
                        Svz[k] = 0;
                        A[k] = 0;
                        for (i = 1; i <= n11; i++)
                            Svz[k] = Svz[k] + rad2[i][k] * y1_2[i].average;
                    }
                    for (k = 1; k <= p; k++)
                        for (i = 1; i <= p; i++)
                            A[k] = A[k] + Szz[k][i] * Svz[i];
                    s3 = 0;
                    for (i = 1; i <= n11; i++)
                    {
                        s = A[1] + A[2] * rad1[i][2];
```

