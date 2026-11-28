```
// and print the resulting distribution
std::cout << "=====" << std::endl;
for (auto elem : valuecounter) {
    std::cout << std::setw(3) << elem.first << " : "
              << elem.second << std::endl;
}
std::cout << "=====" << std::endl;
std::cout << std::endl;
}
```

```
int main()
{
    std::knuth_b e;

    std::uniform_real_distribution<> ud(0, 10);
    distr(ud,e,"uniform_real_distribution");

    std::normal_distribution<> nd;
    distr(nd,e,"normal_distribution");

    std::exponential_distribution<> ed;
    distr(ed,e,"exponential_distribution");

    std::gamma_distribution<> gd;
    distr(gd,e,"gamma_distribution");
}
```

On my machine, the program has the following output (distributed over two columns):

| uniform_real_distribution: | normal_distribution: |
|---|---|
| - min(): 0<br>- max(): 10<br>- values: 8.30965 1.30427 9.47764 3.83416<br><br>0: 20087<br>1: 20057<br>2: 19878<br>3: 20147<br>4: 20005<br>5: 20118<br>6: 19903<br>7: 19886<br>8: 20003<br>9: 20026<br>----- | - min(): 2.22507e-308<br>- max(): 1.79769e+308<br>- mean: -0.131724 0.117963 -0.140331 0.538967<br>- values:<br><br>-4: 9<br>-3: 245<br>-2: 4329<br>-1: 19048<br>0: 136947<br>1: 26987<br>2: 4577<br>3: 438<br>4: 9<br>----- |