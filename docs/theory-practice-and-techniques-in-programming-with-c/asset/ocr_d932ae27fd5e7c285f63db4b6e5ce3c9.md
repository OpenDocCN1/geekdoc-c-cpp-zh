```
int main()
{
    using namespace std;
    int ar[] = { 1,2,3,4,5,6,7,8,9,10 };
    for (int m : ar)
    {
        cout << m << endl;
    }
    return 0;
}
```

Output
1
2
3
4
5
6
7
8
9
10

This is very simple. Here, the variable m will go to every element of the array ar and will take its value.

So, in the first iteration, m is the 1st element of array ar i.e. 1.

In second iteration, it is the 2nd element i.e. 2 and so on. Just focus on the syntax of this for loop, rest of the part is very easy.