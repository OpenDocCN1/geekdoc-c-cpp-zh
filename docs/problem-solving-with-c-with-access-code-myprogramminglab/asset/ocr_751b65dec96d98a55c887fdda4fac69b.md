# DISPLAY 7.6 Test of Function input_data (part 2 of 3)

```
47             << plant_number << endl;
48             get_total(a[plant_number - 1]);
49         }
50     }
51
52     //Uses iostream:
53     void get_total(int& sum)
54     {
55         using namespace std;
56         cout << "Enter number of units produced by each department.\n"
57              << "Append a negative number to the end of the list.\n";
58
59         sum = 0;
60         int next;
61         cin >> next;
62         while (next > 0)
63         {
64             sum = sum + next;
65             cin >> next;
66         }
67
68         cout << "Total = " << sum << endl;
69     }
70
```

# Sample Dialogue

Enter production data for plant number 1.
Enter number of units produced by each department.
Append a negative number to the end of the list.
1 2 3 -1
Total = 6

Enter production data for plant number 2.
Enter number of units produced by each department.
Append a negative number to the end of the list.
0 2 3 -1
Total = 5

Enter production data for plant number 3.
Enter number of units produced by each department.
Append a negative number to the end of the list.
2 -1
Total = 2