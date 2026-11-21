# Code that uses the CustomList<> class

```
// Test 1
CustomList<int>^ list1 = gnew CustomList<int>();
int i1 = 11;
int i2 = 7;
list1->Add(i1);
list1->Add(i2);
MessageBox::Show(list1->ToString(), "List 1 - ints");

// Test 2
CustomList<Product>^ list2 = gnew CustomList<Product>();
Product^ p1 = gnew Product("VB08", "Murach's Visual Basic 2008", 54.50);
Product^ p2 = gnew Product("CS08", "Murach's C# 2008", 54.50);
list2->Add(p1);
list2->Add(p2);
MessageBox::Show(list2->ToString(), "List 2 - Products");
```

# The resulting dialog boxes

![](bbox=[0.156, 0.38, 0.63, 0.5])

# Description

+   - The generic CustomList<> class works like the generic collection classes of the .NET Framework described in chapter 8.
+   - The resulting output shown above assumes that the Product class includes a ToString method that displays the product code, description, and price separated by tabs.