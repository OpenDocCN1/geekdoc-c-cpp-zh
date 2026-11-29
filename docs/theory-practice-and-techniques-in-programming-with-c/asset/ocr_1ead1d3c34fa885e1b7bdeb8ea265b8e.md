```
#include <iostream.h>
void main()
{
    float minf= MINFLOAT;
    cout << minf << endl;
    minf=minf/1000000;
    cout << minf << endl;
}
```

1.4013e-45
0

7. Since floating number numbers are approximations to the actual number there exist a problem with roundoff errors as demonstrated here:

```
#include <iostream.h>
main()
{
    float value,sum;
    int count;
    sum=0.0;
    value=1e-3;
    for(count=0;count<1000;count++) sum+=value;
    cout << sum <<endl;
}
```