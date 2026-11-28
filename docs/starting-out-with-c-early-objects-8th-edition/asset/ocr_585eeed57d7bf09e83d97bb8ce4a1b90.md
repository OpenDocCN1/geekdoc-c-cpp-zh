```
public:
    DonationList(int num, double gifts[]);
    ~DonationList();
    void show();
    void showSorted();
};
```

Table 10-2 lists and describes the class's member variables.

# Table 10-2 Description of Member Variables

| Member Variable | Description |
| :--- | :--- |
| numDonations | An integer that will hold the number of donations received. This value will be used to dynamically allocate arrays for holding and processing the donation values. |
| donations | A pointer that will point to a dynamically allocated array of doubles containing the donation amounts. |
| arrPtr | A pointer that will point to an array of pointers. The array of pointers will be dynamically allocated. Each element of the array will point to an element of the donations array. |

In this class, the donation values will be stored in their original order in a dynamically allocated array of doubles. The donations member will point to the array. We will refer to this array as the donations array. The following statement shows how the donations member will be defined.

```
double *donations;
```

The arrPtr member will also point to a dynamically allocated array. Its array, however, will be an array of pointers. The elements of the array are pointers to doubles. The following statement shows how the arrPtr member will be declared.

```
double **arrPtr;
```

Since the arrPtr member will point to an array of pointers, it is a pointer-to-a-pointer. That is why two asterisks appear in the declaration statement. The pointer that arrPtr points to is a pointer to a double. Figure 10-10 illustrates arrPtr as a pointer to an array of pointers-to-doubles.

# Figure 10-10

![](bbox=[0.365, 0.785, 0.625, 0.92])