```
float find_stddev(int a[], int n);
int main(void)
{
int a[10], n;
float mean, variance, stddev;
cout << "Enter the number of values \\n";
cin >> n;
cout << "Enter the values of the array \\n";
read(a, n);
cout << "The List of values \\n";
display(a, n);
mean = find_mean(a, n);
cout << "mean = " << mean << "\\n";
variance = find_variance(a, n);
cout << "Variance = " << variance << "\\n";
stddev = find_stddev(a, n);
cout << "stddev = " << stddev << "\\n";
return 0;
}
```

```
void read(int a[], int n)
{
int i;
for(i = 0; i < n; i++)
cin >> a[i];
}
```

```
void display(int a[], int n)
{
int i;
for(i = 0; i < n; i++)
cout << setw(4) << a[i];
}
```

```
float find_mean(int a[], int n)
{
float sum = 0, avg;
int i;
for(i = 0; i < n; i++)
sum += a[i];
avg = (float) sum / n;
return avg;
}
```