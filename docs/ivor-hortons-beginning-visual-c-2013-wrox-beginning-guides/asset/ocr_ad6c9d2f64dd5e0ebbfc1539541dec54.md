```
cout << endl << "Enter gas quantity: ";
cin >> gas[count]; // Read gas quantity
cout << "Enter odometer reading: ";
cin >> miles[count]; // Read odometer value

++count;
cout << "Do you want to enter another(y or n)? ";
cin >> indicator;
}
if(count <= 1) // count = 1 after 1 entry completed
{ // ... we need at least 2
cout << endl << "Sorry - at least two readings are necessary.";
return 0;
}

// Output results from 2nd entry to last entry
for(int i = 1; i < count; i++)
{
cout << endl
<< setw(2) << i << ". " // Output sequence number
<< "Gas purchased = " << gas[i] << " gallons" // Output gas
<< " resulted in "
<< (miles[i] - miles[i - 1])/gas[i] << " miles per gallon.";
}
cout << endl;
return 0;
}
```

The program assumes that you fill the tank each time, so the gas bought was the amount used by driving the distance recorded. Here's an example of the output:

```
Enter gas quantity: 12.8
Enter odometer reading: 25832
Do you want to enter another(y or n)? y
Enter gas quantity: 14.9
Enter odometer reading: 26337
Do you want to enter another(y or n)? y
Enter gas quantity: 11.8
Enter odometer reading: 26598
Do you want to enter another(y or n)? n

1.Gas purchased = 14.9 gallons resulted in 33.8926 miles per gallon.
2.Gas purchased = 11.8 gallons resulted in 22.1186 miles per gallon.
```

# How It Works

Because you need to take the difference between two odometer readings to calculate the miles covered for the gas used, you use only the odometer reading from the first pair of input values — you ignore the gas bought in the first instance as that would have been used earlier. During the second period in the output, the traffic must have been really bad — or maybe the parking brake was left on.

The dimensions of the arrays gas and miles that store the input data are determined by the value of the constant, MAX. By changing the value of MAX, you can change the program to accommodate a different