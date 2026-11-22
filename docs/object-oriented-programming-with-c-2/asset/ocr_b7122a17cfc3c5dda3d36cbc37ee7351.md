# Program 13.22 To Illustrate Nesting of Member Functions in a Class

```
#include <iostream.h>
class permutation
{
    private:
    int n, r;
    int n_fact();
    int nr_fact();
    public:
    void get_nr();
    void display_npr();
};
void permutation :: get_nr()
{
    cout << "Enter the values of n and r \n";
    cin >> n >> r;
}
int permutation :: n_fact()
{
    int i, f = 1;
    for(i = 1; i <= n; i++)
    f *= i;
    return f;
}
int permutation :: nr_fact()
{
    int i, f = 1;
    for(i = 1; i <= n - r; i++)
    f *= i;
    return f;
}
void permutation :: display_npr()
{
    int npr;
    npr = n_fact() / nr_fact();
    cout << "npr = " << npr << "\n";
}
int main(void)
{
    permutation p;
}
```