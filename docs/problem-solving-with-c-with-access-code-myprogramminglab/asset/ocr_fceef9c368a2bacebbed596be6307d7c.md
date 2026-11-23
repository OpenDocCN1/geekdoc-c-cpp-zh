# DISPLAY 7.1 Program Using an Array

```
1 //Reads in 5 scores and shows how much each
2 //score differs from the highest score.
3 #include <iostream>
4
5 int main( )
6 {
7     using namespace std;
8     int i, score[5], max;
9
10    cout << "Enter 5 scores:\\n";
11    cin >> score[0];
12    max = score[0];
13    for (i = 1; i < 5; i++)
14    {
15        cin >> score[i];
16        if (score[i] > max)
17            max = score[i];
18    }
19    //max is the largest of the values score[0],..., score[i].
20
21    cout << "The highest score is " << max << endl
22         << "The scores and their\\n"
23         << "differences from the highest are:\\n";
24    for (i = 0; i < 5; i++)
25        cout << score[i] << " off by "
26             << (max - score[i]) << endl;
27
28    return 0;
29 }
```

# Sample Dialogue

Enter 5 scores:
5 9 2 10 6
The highest score is 10
The scores and their
differences from the highest are:
5 off by 5
9 off by 1
2 off by 8
10 off by 0
6 off by 4