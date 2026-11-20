```
{
rectangle(20,20,170,200); //Draw rectangle around menu items
rectangle(24,24,166,195); //Draw second rectangle around
//menu items
for(i = 0; i <= max_item-1; i++)
{
if(i == vpos)
{
setcolor(GREEN);
settextstyle(TRIPLEX_FONT, HORIZ_DIR, 1);
outtextxy(30, row, vmenu[i]);
row = row + textheight(vmenu[i]) + 10 ;
setcolor(WHITE);
}
//end of for loop
row = 30;
if(kbhit( ))
{
ch = getch();
switch(ch)
{
case 72: //for up arrow key
vpos = (vpos > 0) ? --vpos : max_item-1;
break;
case 80: //for down arrow key
vpos = (vpos < max_item-1) ? ++vpos : 0;
break;
case 13:
//this code is for to clear the previous message
for(i = 20; i <= 60; i++)
{
gotoxy(i, 15);
cout<<" ";
}
gotoxy(20,15); //Now display new message
cout<<"You have selected "<<vmenu[vpos]<<" option";
break;
case 27: //for escape
exit(0);
```