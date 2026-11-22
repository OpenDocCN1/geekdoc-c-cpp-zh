```
std::cout << << *start << "; "; start++;
}
}
int main()
{
int t1[] = { 1, 7, 8, 4, 5 };
list<int> t1(t1, t1 + 5);
int t2[] = { 3, 2, 6, 9, 0 };
list<int> t2(t2, t2 + 5);
l1.sort(mycomparison);
l2.sort(mycomparison);
l1.merge(l2,mycomparison);
print(l1.begin(), l1.end());
print(l2.begin(), l2.end()); cout<<endl;
return 0;
}
```

+   A. program outputs: 9 8 7 6 5 4 3 2 1 0
+   B. program outputs: 9 8 7 6 5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0
+   C. program outputs: 9 8 7 6 5 4 3 2 1 0 9 6 3 2 0
+   D. program outputs: 0 1 2 3 4 5 6 7 8 9 0 2 3 6 9
+   E. program outputs: 0 1 2 3 4 5 6 7 8 9

Answer: A

Explanation:

QUESTION NO: 212