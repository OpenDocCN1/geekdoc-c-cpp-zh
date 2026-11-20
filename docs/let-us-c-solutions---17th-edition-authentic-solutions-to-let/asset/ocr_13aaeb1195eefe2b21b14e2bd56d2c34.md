```
void with_dep (int ano, float amount);
void deposit (int ano, float amount);
void withdrawal (int ano, float amount);
void low_bal();
void display();
void setcustdata();
int main()
{
int i, ano, choice;
float amount;
/* initialise Customer record */
setcustdata();
/* display record of all the customers */
display();
/* print name and account number of the customer whose balance is less then 100 */
low_bal();
/* withdraw or deposit the amount in account */
printf ("nEnter acco number and amount:");
scanf ("%d%f", &ano, &amount);
with_dep (ano, amount);
/*display all the records of the customers*/
display();
return 0;
}
void with_dep (int ano, float amount)
{
```