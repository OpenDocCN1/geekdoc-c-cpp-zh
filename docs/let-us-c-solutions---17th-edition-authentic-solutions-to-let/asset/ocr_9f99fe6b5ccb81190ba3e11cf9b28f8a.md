```
*rear = item;
}
else
printf ("\nDeQueue full");
}
}
/* Function to add item at front */
void add_front (int item)
{
int i, j;
if (front == NULL)
{
front = a;
*(front) = item;
rear = a;
}
else
{
front = a;
j = rear - front;
if (j != 25)
{
for (i = j + 1; i >= 0; i--)
front [i] = front [i - 1];
*(front + 0) = item;
rear++;
```