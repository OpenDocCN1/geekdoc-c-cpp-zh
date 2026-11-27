```
void Donatlist::showsorted()
{
    for (int count = 0; count < numDonations; count++)
        cout << " " << donations[count] << endl;
}
}
```

# The Entire Class Listing

The class in its entirety is shown here.

# Contents of donatlist.h

```
1 #ifndef DONATLIST_H
2 #define DONATLIST_H
3
4 class DonationList
5 {
6 private:
7     double *donations;
8     int numDonations;
9     void selectSort();
10    void selectSort();
11 public:
12    DonationList(int num, double gifts[]);
13    ~DonationList();
14    void showArray() const;
15    void showSorted() const;
16 };
17
18 #endif
```

# Contents of donatlist.cpp