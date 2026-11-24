```
section2_symb= ' ,section2_bglcr=BROWN,section2_fgclr=BLUE;
return 1;
}
```

```
/** Adds animation to a text */
BlinkText(const int r,const int c,char txt[],int bgclr,int fgclr,int BGCLR2,int FGCLR2,int blink,const int dly)
{
    int len_strlen(int txt);
    BGCLR2=bgclr;FGCLR2=BLUE;
    htskin(r,c,' ',len,bgclr,bgclr,0);
    print2Screen(r,c,txt,bgclr,fgclr,blink);
    write2Screen(r,c,animcounter1,txt[animcounter1],BGCLR2,FGCLR2,0);
    write2Screen(r,c,animcounter2,txt[animcounter1],BGCLR2,FGCLR2,0);
    write2Screen(r,c,animcounter3,txt[animcounter2],BGCLR2,FGCLR2,0);
    write2Screen(r,c,animcounter4,txt[animcounter3],BGCLR2,FGCLR2,0);
    write2Screen(r,c,animcounter5,txt[animcounter4],BGCLR2,FGCLR2,0);
    write2Screen(r,c,animcounter6,txt[animcounter5],BGCLR2,FGCLR2,0);
    delay(dly*2);
    write2Screen(r,c,animcounter1,txt[animcounter1],bgclr,fgclr,0);
    write2Screen(r,c,animcounter2,txt[animcounter1],bgclr,fgclr,0);
    write2Screen(r,c,animcounter3,txt[animcounter2],bgclr,fgclr,0);
    write2Screen(r,c,animcounter4,txt[animcounter3],bgclr,fgclr,0);
    write2Screen(r,c,animcounter5,txt[animcounter4],bgclr,fgclr,0);
    write2Screen(r,c,animcounter6,txt[animcounter5],bgclr,fgclr,0);
    animcounter++;
    if(animcounter==5 >> len) animcounter=0;
    return;
}
```

```
/** Displays a single character with its attribute */
write2screen(int row,int col,char ch,int bg_color,int fg_color,int blink)
{
    int attr;
    char far *v;
    char far *ptr=(char far *)0xB8000000;
    if(blink==0)
    blink=128;
    attr=bg_color<<blink;
    attr-=attr<<4;
    attr+=fg_color;
    attr+=attr<<blink;
```

```
vptr=row*160+col*2; /*Calculates the video memory address corresponding to row & col */
**vch;
*v++;
*v=attr;
return 0;
}
```

```
/** Prints text with color attribute direct to the screen*/
print2screen(int row,int col,char string[],int bg_color,int fg_color,int blink)
{
    int i;
    len=strlen(string);
    while(i<=80)
    {
        j++;
        if(i==79)
        {
            j=0;
            i++;
        }
        write2screen(i,j,string[strm],bg_color,fg_color,blink); /*See below function*/
        strm++;
        if(strmo > len-1)
        break;
    }
    return;
}
```

```
/** Prints text horizontally */
htskin(int row,int column,char sym,int no,int bg_color,int fg_color,int blink)
{
    int i;
    for(i=0;i<no;++)
    {
        write2screen(row,column++,sym,bg_color,fg_color,blink); /*Print one symbol*/
    }
    return;
}
/** Print text vertically */
vtskin(int row,int column,char sym,int no,int bg_color,int fg_color,int blink)
{
    int i;
    for(i=0;i<no;++)
    {
        write2screen(row++,column,sym,bg_color,fg_color,blink); /*Print one symbol*/
    }
    return;
}
/** Shows a message box */
messagebox(int row,int column,char message[50],char heading[10],char sym,int borderclr,int bg_color,int fg_color,int blink)
```