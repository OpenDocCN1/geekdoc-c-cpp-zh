```
while (cin>>temp)        // read
temps.push_back(temp);    // put into vector
```

The cin>>temp reads a double, and that double is pushed into the vector (placed at the back). We have seen those individual operations before. What's new here is that we use the input operation, cin>>temp, as the condition for a while-loop. Basically, cin>>temp is true if a value was read correctly and false otherwise, so that while-loop will read all the doubles we give it and stop when we give it anything else. For example, if you typed

+   1.2 3.4 5.6 7.8 9.0 |

then temps would get the five elements 1.2, 3.4, 5.6, 7.8, 9.0 (in that order, for example, temps[0]==1.2). We used the character "|" to terminate the input – anything that isn't a double can be used. In §10.6 we discuss how to terminate input and how to deal with errors in input.

Once we get data into a vector we can easily manipulate it. As an example, let's calculate the mean and median temperatures:

```
// compute mean and median temperatures
int main()
{
    vector<double> temps;    // temperatures
    double temp;
    while (cin>>temp)    // read
        temps.push_back(temp);    // put into vector

    // compute mean temperature:
    double sum = 0;
    for (int i = 0; i<temps.size(); ++i) sum += temps[i];
    cout << "Average temperature: " << sum/temps.size() << endl;

    // compute median temperature:
    sort(temps.begin(),temps.end());    // sort temps
    cout << "Median temperature: " << temps[temps.size()/2] << endl;
}
```

We calculate the average (the mean) by simply adding all the elements into sum, and then dividing the sum by the number of elements (that is, temps.size()):

```
// compute average temperature:
double sum = 0;
```