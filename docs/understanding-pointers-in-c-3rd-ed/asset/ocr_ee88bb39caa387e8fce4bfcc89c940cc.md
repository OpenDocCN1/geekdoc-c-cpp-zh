```
int i;
void add_dq (struct node**, struct node**, int, char*);
char* del_dq (struct node**, struct node**, int);
void push (struct node**, char*);
char* pop (struct node**);
```

```
main()
{
char ad;
int s, lane = -1, min, lc;
clrscr();
while (1)
{
for (i = 0; i < 5; i++)
{
printf("lane %d: ", i);
q_display(front[i]);
}
printf("\nArrival/Departure/Quit? (A/D/Q): ");
ad = getch();
if (ad == 'Q')
exit(1);
printf("\nEnter license plate num.");
gets(plate);
ad = toupper(ad);
if (ad == 'A') /* arrival of car */
{
lane = -1; /* assume no lane is available */
min = 10;
for (i = 0; i < 5; i++)
{
s = count(front[i]);
if (s < min)
```

```
{
min = s;
lane = i;
}
if (lane == -1)
printf("\nNo room available");
else
{
add_dq (&front[lane], &rear[lane], BOT, plate);
printf("\npark car at lane %d slot %d\n", lane, s);
}
else if (ad == 'D') /* departure of car */
{
for (i = 0; i < 5; i++)
{
s = search(front[i], plate);
if (s != -1)
{
lane = i;
break;
}
}
if (i == 5)
printf("\nno such car!!\n");
else
{
printf("\ncar found at lane %d slot %d\n", lane, s);
del_dq (&front[lane], &rear[lane], s);
}
else if (ad == 'Q')
exit(1);
}
```