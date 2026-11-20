```
{
int game;
int cnt, count = 0;
printf ("nEnter any number:");
scanf ("%d", &game);
/* count the no of games won */
for (cnt = 1; cnt <= 256; cnt *= 2)
{
if ((game & cnt) == cnt) /* bits 0 to 7 */
count++;
}
printf ("Matches won by the college are: %d\n", count);
if (count >= 5)
{
printf ("College won Champion of Champions trophy\n");
printf ("The games won by the college are:\n");
if ((game & 1) == 1) /* bit 0 */
printf ("Cricket\n");
if ((game & 2) == 2) /* bit 1 */
printf ("Basketball\n");
if ((game & 4) == 4) /* bit 2 */
printf ("Football\n");
if ((game & 8) == 8) /* bit 3 */
printf ("Hockey\n");
if ((game & 16) == 16) /* bit 4 */
printf ("Lawn tennis\n");
}
```