```
else
{
for (j = 0; j <= i - 1; j ++)
front [j] = front [j + 1];
*rear = 0;
rear--;
}
}
return item;
}
/* Function to add item to rear */
void add_rear (int item)
{
int i, j;
if (front == NULL)
{
front = a;
*front = item;
rear = a;
}
else
{
i = rear - front;
if (i != 25)
{
rear++;
```