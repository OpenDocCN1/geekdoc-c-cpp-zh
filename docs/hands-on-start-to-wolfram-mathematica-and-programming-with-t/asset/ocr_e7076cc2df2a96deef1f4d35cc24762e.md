The data is returned as a **TimeSeries** object. The temporal nature of the dataset is not of interest in this example, so the values can be extracted from the **TimeSeries** object by using the **"Values"** property.

```
myData[["Values"]]
```

```
{ $5.31005 \times 10^8$ per year , $6.75723 \times 10^8$ per year ,
$8.46507 \times 10^8$ per year , $1.16386 \times 10^9$ per year , $1.52756 \times 10^9$ per year ,
$1.41836 \times 10^9$ per year , $1.68312 \times 10^9$ per year , $2.22654 \times 10^9$ per year ,
$2.53233 \times 10^9$ per year , $2.87673 \times 10^9$ per year , $3.40902 \times 10^9$ per year ,
$3.52151 \times 10^9$ per year , $3.2328 \times 10^9$ per year , $2.78853 \times 10^9$ per year ,
$2.88783 \times 10^9$ per year , $3.00841 \times 10^9$ per year , $4.02219 \times 10^9$ per year ,
$5.56538 \times 10^9$ per year , $6.15649 \times 10^9$ per year , $5.71888 \times 10^9$ per year ,
$6.52154 \times 10^9$ per year , $6.96614 \times 10^9$ per year , $7.13879 \times 10^9$ per year ,
$6.26935 \times 10^9$ per year , $6.44162 \times 10^9$ per year , $7.18179 \times 10^9$ per year ,
$7.50195 \times 10^9$ per year , $7.59613 \times 10^9$ per year , $8.46834 \times 10^9$ per year ,
$8.92819 \times 10^9$ per year , $8.92474 \times 10^9$ per year , $8.12616 \times 10^9$ per year ,
$9.1618 \times 10^9$ per year , $1.1297 \times 10^{10}$ per year , $1.37044 \times 10^{10}$ per year ,
$1.67493 \times 10^{10}$ per year , $1.70413 \times 10^{10}$ per year , $2.12938 \times 10^{10}$ per year ,
$1.75307 \times 10^{10}$ per year , $1.28553 \times 10^{10}$ per year , $1.32369 \times 10^{10}$ per year }
```

The values are given in unitized form, and only the magnitude is of interest, so the **QuantityMagnitude** function is used to discard the units and return the values.