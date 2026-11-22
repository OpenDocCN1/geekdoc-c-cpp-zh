| Step Size, °C | ΔH | εr (%) |
| :--- | :--- | :--- |
| 300 | 96.048 | 125 |
| 150 | 43.029 | 0.7 |
| 100 | 42.864 | 0.3 |
| 50 | 42.765 | 0.07 |
| 25 | 42.740 | 0.018 |
| 10 | 42,733.3 | <0.01 |
| 5 | 42,732.3 | <0.01 |
| 1 | 42,732.01 | <0.01 |
| 0.05 | 42,732.00003 | <0.01 |

The results using the trapezoidal rule are listed in Table 24.1. It is seen that the trapezoidal rule is also capable of estimating the total heat very accurately. However, a small step (< 10°C) is required for five-place accuracy. The same calculation can also be implemented with software. For example, MATLAB yields

```
>> m=1000;
>> DH=m*h*quad (@(T) 0.132+1.56e-4*T^2+6.4e-7*T.^2,-100,200)
DH =
42732
```

# 24.2 EFFECTIVE FORCE ON THE MAST OF A RACING SAILBOAT (CIVIL/ENVIRONMENTAL ENGINEERING)

Background. A cross section of a racing sailboat is shown in Fig. 24.1a. Wind forces (f) exerted per foot of mast from the sails vary as a function of distance above the deck of

![](bbox=[0.01, 0.57, 0.79, 0.95])