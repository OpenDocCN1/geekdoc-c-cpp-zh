![](bbox=[0.19, 0.1, 0.77, 0.46])

# Figure 2.8 Plot of Cost and Sales data

Finally, the script will write the data to a new file called *newfile.dat* in a different order. The sales will be the first row, and the costs will be the second row. For example, if the file is as shown above, the resulting file will store the following:

| 800 | 650 | 1001 | 1300 | 1221 |
| --- | --- | --- | --- | --- |
| 1100 | 1233 | 1111 | 1222 | 999 |

It should not be assumed that the number of lines in the file is known.

```
salescosts.m

load costssales.dat

costs = costssales(:,1);
sales = costssales(:,2);

len = length(costs); % or sales

x = 1:len; % Note: not necessary
plot(x,costs,'ko')
hold on
plot(x,sales,'k*')
legend('Costs', 'Sales')
fprintf('There were %d quarters in the file\n', len)
neworder = rot90(costssales)
```