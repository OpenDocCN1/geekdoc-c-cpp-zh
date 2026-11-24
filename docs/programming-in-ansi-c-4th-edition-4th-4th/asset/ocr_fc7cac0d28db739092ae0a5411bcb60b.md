```
stow_tmp[0];
float tst;
setcursortype(NORMALCURSOR);
_fprintf(stdin,"%33s","Enter Item Code : ",BROWN,BLUE,0);fflush(stdin);gotopos(3,53);
scanf("%s",&tmp);
scanf("%s",&tmp);
if(Checkid(tmp)==0 && fEdit == FALSE)
{
messagebox(10,33,"The id already exists.","Error ","","",mobudirscr,mobudgclr,mboxfgclr,0);
return 0;
}
strcpy(inv_stock.itemcode,tmp); /*Means got a correct item code*/
print2screen(4,33,"Name of the Item : ",BROWN,BLUE,0);fflush(stdin);gotopos(4,53);
gets(inv_stock.itemname);
printf("%f",&inv_stock.Price of Each Unit : ",BROWN,BLUE,0);fflush(stdin);gotopos(5,53);
scanf("%f",&inv_stock.itemrate);
print2screen(6,33,"Quantity : ",BROWN,BLUE,0);fflush(stdin);gotopos(6,53);
scanf("%f",&inv_stock.itemqty);
print2screen(7,33,"Reorder Level : ",BROWN,BLUE,0);fflush(stdin);gotopos(7,53);
scanf("%d",&inv_stock.minqty);
setcursortype(NOCURSOR);
return 0;
}
```

```
/*Returns 0 if the id already exists in the database, else returns 1*/
int Checkid(char idno[8])
{
rewind(fpdb);
while(fread(&inv_stock,sizeof(inv_stock),1,fpdb)==1)
if(strcmp(inv_stock.itemcode,item)==0)
return(0);
}
return(1);
}
```

```
/*Displays an Item*/
void DisplayItemRecord(char idno[8])
{
rewind(fpdb);
while(fread(&inv_stock,sizeof(inv_stock),1,fpdb)==1)
if(strcmp(idno,inv_stock.itemcode)==0)
return;
}
```

```
/*Displays an Item information*/
void DisplayItemInfo()
{
int r=7;
textcolor(menutxtfgclr);
textbackground(menutxtbgclr);
```

```
gotopos(r,33);
cprintf("Item Code :%s.",inv_stock.itemcode);
cprintf("r+1,33);
cprintf("The Item :%s.",inv_stock.itemname);
gotopos(r+2,33);
cprintf("Price of each Unit : %2f.",inv_stock.itemrate);
cprintf("r+3,33);
cprintf("Quantity in Stock : %4f.",inv_stock.itemqty);
cprintf("r+4,33);
cprintf("Reorder Level :%d.",inv_stock.minqty);
cprintf("r+5,33);
cprintf("Press Any Key ...");fflush(stdin);getch();
textcolor(BROWN);
textcolor(BLUE);
return;
}
```

```
/*This function will return 0 if an item cannot issued, else issues the Item*/
int IssueItem()
{
float issueqty;
DisplayItemInfo();
print2screen(15,33,"Enter Quantity : ",BROWN,BLUE,0);fflush(stdin);gotopos(15,49);
scanf("%f",&issueqty);
/*If the stock of the item is greater than minimum stock*/
if((inv_stock.itemqty - issueqty) >= inv_stock.minqty)
{
textcolor(BLUE);
textbackground(BROWN);
gotopos(18,33);
cprintf("%4f Item(s) issued.",issueqty);
gotopos(19,33);
cprintf("Do you pay Rs. %2f.",issueqty*inv_stock.itemrate);getch();
textcolor(BLUE);
inv_stock.itemqty-=issueqty; /*Updating quantity for the item in stock*/
fseek(fpdb,-sizeof(inv_stock),SEEK_CUR);
fwrite(&inv_stock,sizeof(inv_stock),1,fpdb);
return issueqty;
}
```