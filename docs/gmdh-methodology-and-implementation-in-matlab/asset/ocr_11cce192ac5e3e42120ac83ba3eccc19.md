# Table 6.1. Mean residual (%) using different methodologies.

Mean Residual (%)

| Temperature Sensors Monitoring | GM DH + ANNs | ANNs | GM DH |
|---|---|---|---|
| T1 | 0.2257 | 0.4821 | 0.0137 |
| T2 | 0.1920 | 0.5142 | 0.0144 |
| T3 | 0.2706 | 0.9822 | 0.0091 |
| T4 | 0.2380 | 0.8297 | 0.0053 |
| T6 | 0.2344 | 0.5924 | 0.0053 |
| T7 | 0.1896 | 1.0946 | 0.0131 |
| T8 | 0.1455 | 1.5001 | 0.0017 |
| T9 | 0.2042 | 0.7424 | 0.0141 |

# 7. RESULTS

# 7.1. Temperature Sensor Monitoring Using GM DH and Neural Networks MATLAB Code

The codes were developed by using the Neural Network toolbox of Matlab (R2010a) software. It will be necessary to use the following files: gm dh_lear1_2014.m (main program), GM DH2lear1.m (matlab function), datos.mat (database) and rede1.m (used to train the neural network).

The file gm dh_lear1_2014.m is the main program of this work and it will be used to obtain the Z matrix, a better database estimative. The code below shows how it was performed.

```
>>> clear all % Clear all the commands used in matlab software
>>> clear all % Clear all the windows used in matlab software
>>> load dados % Load da database
>> x = dados;
>>>
>> clear dados
```

The database x is a matrix composed by 400 lines and 11 columns. These data were generated from the IEA-R1 theoretical model (see Chapter 5). The data samples were obtained by varying the Nuclear Power variable (potnuc) from 5% to 100%, in 5% steps, where 20 patterns were taken for every condition in the power range considered,